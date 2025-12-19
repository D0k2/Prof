Хорошо, я понял задачу.

Есть важный нюанс: в цифровых чеках ФНС **нет явного поля "это весовой товар"**. Там есть только поле `quantity` (количество).
Поэтому, чтобы разделить "штуки" и "вес", я применю следующую логику в скрипте:
1.  Если число в поле `quantity` дробное (например, `0.5`, `1.234`) — скрипт считает это весом, переводит в **граммы** и ставит количество **1**.
2.  Если число целое (например, `1`, `10`) — скрипт считает это количеством (штуки), а вес оставляет пустым.

token = 36874.9PhpolYkqlctVO4yV

Вот полностью переписанный код с учетом всех твоих требований:

```python
import requests
import time
import random
import pandas as pd
from datetime import datetime
import os

# --- НАСТРОЙКИ ---
API_TOKEN = "ТВОЙ_ТОКЕН_ЗДЕСЬ"
INPUT_FILE = "codes.txt"
OUTPUT_FILE = "result.xlsx"
MAX_DAILY_LIMIT = 15

def get_check_data(qr_string):
    """Отправляет запрос к API и возвращает JSON с данными чека"""
    url = "https://proverkacheka.com/api/v1/check/get"
    payload = {"token": API_TOKEN, "qrraw": qr_string.strip()}
    
    # Попытки получения
    for attempt in range(1, 5):
        try:
            response = requests.post(url, data=payload, timeout=15)
            if response.status_code != 200:
                print(f"Ошибка HTTP: {response.status_code}")
                return None
            
            data = response.json()
            code = data.get('code')

            if code == 1:
                return data['data']['json']
            elif code == 2:
                print(f"  ...ожидание обработки ФНС (попытка {attempt})...")
                time.sleep(2)
                continue
            elif code == 3:
                print("! Ошибка: Превышен лимит запросов.")
                return None
            elif code == 0:
                print("! Ошибка: Некорректный QR-код.")
                return None
            else:
                return None     
        except Exception as e:
            print(f"! Ошибка соединения: {e}")
            return None
    return None

def format_date_rus(date_str):
    """Преобразует дату из 2023-10-05T15:30 в 05.10.2023"""
    try:
        dt = datetime.fromisoformat(date_str)
        return dt.strftime("%d.%m.%Y")
    except:
        return date_str

def main():
    # 1. Чтение файла
    if not os.path.exists(INPUT_FILE):
        print(f"Файл {INPUT_FILE} не найден! Создайте его и добавьте строки QR-кодов.")
        return

    with open(INPUT_FILE, 'r', encoding='utf-8') as f:
        lines = [line.strip() for line in f if line.strip()]

    total_codes = len(lines)
    print(f"Найдено кодов для обработки: {total_codes}")

    # 2. ЗАЩИТА №1: Лимит запросов
    if total_codes > MAX_DAILY_LIMIT:
        print("\n" + "!"*50)
        print(f"ВНИМАНИЕ: В файле {total_codes} строк.")
        print(f"Вы превышаете безопасный лимит ({MAX_DAILY_LIMIT} запросов).")
        print("Продолжить? (y/n)")
        print("!"*50)
        choice = input("Ваш выбор: ")
        if choice.lower() != 'y':
            return

    all_products = [] 

    # 3. Основной цикл
    for i, qr_code in enumerate(lines, 1):
        print(f"\n--- Обработка чека {i} из {total_codes} ---")
        
        check_json = get_check_data(qr_code)
        
        if check_json:
            store_name = check_json.get('user', 'Неизвестный магазин')
            raw_date = check_json.get('dateTime', '')
            formatted_date = format_date_rus(raw_date)
            items = check_json.get('items', [])
            
            print(f"Магазин: {store_name} | Товаров: {len(items)}")

            for item in items:
                name = item.get('name', 'Товар без имени')
                raw_quantity = item.get('quantity', 0)
                price_kopecks = item.get('price', 0)     
                sum_kopecks = item.get('sum', 0)         
                
                # --- ЛОГИКА РАЗДЕЛЕНИЯ ВЕСА И КОЛИЧЕСТВА ---
                # Если число дробное (имеет остаток от деления на 1) - считаем это весом
                if raw_quantity % 1 != 0:
                    quantity_final = 1
                    weight_grams = raw_quantity * 1000 # Переводим кг в граммы
                else:
                    quantity_final = int(raw_quantity)
                    weight_grams = 0 # Веса нет, это штучный товар

                # Цены переводим в рубли
                price_per_unit = price_kopecks / 100
                total_price = sum_kopecks / 100

                row = {
                    "QR-код": qr_code,  # 1. Сначала QR
                    "Дата": formatted_date,
                    "Название магазина": store_name,
                    "Название товара": name,
                    "Количество": quantity_final,
                    "Вес (г)": weight_grams,
                    "Цена": total_price,       # Итоговая цена за позицию
                    "Цена за кг/ед": price_per_unit
                }
                all_products.append(row)
        else:
            print("Пропуск чека из-за ошибки.")

        # 4. ЗАЩИТА №2: Случайная задержка
        if i < total_codes:
            sleep_time = random.randint(10, 30)
            print(f"Пауза {sleep_time} сек...")
            time.sleep(sleep_time)

    # 5. Сохранение
    if all_products:
        print(f"\nСохранение в {OUTPUT_FILE}...")
        df = pd.DataFrame(all_products)
        
        # Жесткий порядок столбцов
        cols = [
            "QR-код", 
            "Дата", 
            "Название магазина", 
            "Название товара", 
            "Количество", 
            "Вес (г)", 
            "Цена", 
            "Цена за кг/ед"
        ]
        
        df = df.reindex(columns=cols)
        df.to_excel(OUTPUT_FILE, index=False)
        print("Готово!")
    else:
        print("Нет данных для сохранения.")

if __name__ == "__main__":
    main()
```

### Как пользоваться:
1.  Убедись, что файл `codes.txt` находится в той же папке.
2.  Вставь свой токен в переменную `API_TOKEN`.
3.  Запусти скрипт.

В итоге ты получишь файл Excel, где первым столбцом будет QR-код, а вес (если он есть) будет указан в граммах в отдельной колонке. Штучные товары будут иметь вес `0`.
