# Кто говорит: разметка диалогов в рассказах Чехова и Толстого

Открытый набор данных: 10 русских рассказов, 1147 фрагментов текста. Для каждого фрагмента указано, кто его произносит: рассказчик или конкретный герой.

*Speaker attribution for 10 Russian short stories by Chekhov and Tolstoy (1147 text spans, JSON, CC BY 4.0). The texts are in the public domain.*

## Для чего

- проверить программу, которая определяет говорящего в русской прозе;
- подготовить чтение по ролям, спектакль или аудиокнигу;
- изучать прямую речь: русский диалог с тире сложнее размечать, чем текст в кавычках.

## Рассказы

| Автор | Рассказ | Героев | Фрагментов | Из них речь | Озвучка по ролям |
|---|---|---|---|---|---|
| Антон Чехов | [Хамелеон](stories/chehov-hameleon.json) | 5 | 159 | 124 | [слушать](https://book.actor/classics/c5ded33f5b605cf1) |
| Лев Толстой | [Акула](stories/tolstoy-akula.json) | 3 | 32 | 4 | [слушать](https://book.actor/classics/5f777922e2d08fcc) |
| Антон Чехов | [Толстый и тонкий](stories/chehov-tolstyy-i-tonkiy.json) | 2 | 91 | 62 | [слушать](https://book.actor/classics/c15945cfb4121e34) |
| Антон Чехов | [Лошадиная фамилия](stories/chehov-loshadinaya-familiya.json) | 5 | 184 | 134 | [слушать](https://book.actor/classics/81f74b18c1a3bf7b) |
| Антон Чехов | [Смерть чиновника](stories/chehov-smert-chinovnika.json) | 3 | 99 | 53 | [слушать](https://book.actor/classics/9c4100b34c780ed1) |
| Лев Толстой | [Косточка](stories/tolstoy-kostochka.json) | 3 | 22 | 7 | [слушать](https://book.actor/classics/e3e899b45240b1d1) |
| Антон Чехов | [Ванька](stories/chehov-vanka.json) | 2 | 91 | 38 | [слушать](https://book.actor/classics/7f02140508b34961) |
| Антон Чехов | [Тоска](stories/chehov-toska.json) | 8 | 220 | 111 | [слушать](https://book.actor/classics/092d8765e92de492) |
| Антон Чехов | [Хирургия](stories/chehov-hirurgiya.json) | 2 | 162 | 133 | — |
| Антон Чехов | [Размазня](stories/chehov-razmaznya.json) | 2 | 87 | 65 | [слушать](https://book.actor/classics/b887e704ac8a60b3) |

## Формат

Один рассказ — один файл JSON.

```json
{
  "title": "Хамелеон",
  "speakers": [{"id": 0, "name": "Рассказчик"}, {"id": 1, "name": "Очумелов", "gender": "m"}],
  "lines": [{"n": 1, "paragraph": 1, "kind": "narration", "speaker": 0, "text": "Через базарную площадь идет…"}]
}
```

`kind` — `speech` (произносит герой) или `narration` (слова автора). Слова автора внутри реплики выделены отдельным фрагментом. `paragraph` — номер абзаца.

## Как размечено

Разметку сделала программа [Book.Actor](https://book.actor/) для озвучки этих рассказов по ролям. Полной ручной проверки каждого фрагмента не было, ошибки возможны. Если нашли неверного говорящего, откройте issue с названием рассказа и номером `n`.

## Лицензия

Тексты рассказов — общественное достояние. Разметка — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ru): используйте свободно, со ссылкой на Book.Actor (https://book.actor/).

## Подробнее

- [Те же рассказы, свёрстанные для чтения по ролям](https://book.actor/po-rolyam): список ролей, время чтения, советы для сценки
- [Сколько часов звучит книга: замер на девяти рассказах](https://book.actor/articles/skolko-chasov-zvuchit-kniga)
- [Как подготовить книгу к озвучке по ролям](https://book.actor/articles/kak-podgotovit-knigu-k-ozvuchke-po-rolyam)
- [Сервисы, которые озвучивают книгу по ролям: сравнение](https://book.actor/articles/servisy-ozvuchki-knig-po-rolyam-sravnenie)
