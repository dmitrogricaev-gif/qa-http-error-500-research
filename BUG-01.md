# БАГ-РЕПОРТ: Відсутність обробки помилки 500 при оформленні замовлення

| Поле | Значення |
|------|----------|
| ID | BUG-001 |
| Назва | Сайт ігнорує помилку сервера 500 та оформлює замовлення |
| Серйозність | Major |
| Оточення | Windows 11, Chrome 120, Charles 4.6.8 |

## Кроки відтворення

1. Відкрити https://www.saucedemo.com
2. Авторизуватися (standard_user / secret_sauce)
3. Додати товар у кошик → Checkout
4. У Charles налаштувати Rewrite: Response Status 200 → 500
5. Заповнити форму → Continue → Finish

## Фактичний результат

Замовлення успішно оформлено, з'явилося повідомлення "Thank you for your order!"

## Очікуваний результат

Користувач має побачити повідомлення про помилку сервера

## Скріншоти

- [Налаштування Location](screenshots/rewrite-location.png)
- [Правило Rewrite 200 → 500](screenshots/rewrite-rule.png)
- [Фактичний результат](screenshots/order-success.png)
