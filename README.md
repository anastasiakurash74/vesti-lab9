# vesti-lab9 — форма зворотного зв'язку з клієнтською валідацією

Лабораторна робота №9 (НУ «Львівська політехніка», ПП-24). Проєкт Vesti — персональний цифровий гардероб.

## Що зроблено
- Семантична адаптивна форма (Tailwind CSS, mobile-first): ім'я, email, телефон, повідомлення, згода.
- Клієнтська валідація на Vanilla JS + RegEx (`assets/js/validation.js`): події `input`, `blur`, `submit`.
- Стани полів: normal / focus / error / success; модальне вікно успіху (Esc, фокус, `aria-modal`).
- Доступність: `label for`, `aria-describedby`, `aria-invalid`, `focus-visible`.

## Структура
- `index.html` — лендинг із формою (секція `#feedback`) і модальним вікном
- `assets/js/validation.js` — валідація
- `css/tailwind.css` — зібраний Tailwind (`tools/input.css`, `tailwind.config.cjs`)

## Збирання CSS
`npx tailwindcss -c tailwind.config.cjs -i tools/input.css -o css/tailwind.css --minify`

## Важливо
Бекенду немає: успішне надсилання — імітація, дані нікуди не передаються. Клієнтська валідація не замінює серверну.
