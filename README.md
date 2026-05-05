# Currency Converter

**Автор:** Коньков Михаил 

## Описание
GUI-приложение для конвертации валют с использованием актуальных курсов из внешнего API.

## Как получить API-ключ
1. Зарегистрируйтесь на [exchangerate-api.com](https://www.exchangerate-api.com/)
2. Подтвердите email
3. Скопируйте ключ из личного кабинета
4. Вставьте ключ в файл `currency_converter.py` в переменную `self.api_key`

## Установка и запуск
```bash
git clone https://github.com/yourusername/currency-converter.git
cd currency-converter
pip install requests
python currency_converter.py
