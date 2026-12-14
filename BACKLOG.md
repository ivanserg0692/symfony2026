# Project Backlog / Идеи развития проекта

## English

Ideas for future work. The project tracks approved work separately in [Tasks](README.md#tasks).

- **Server-side search and filters for order history.** Support order number, status, order date range, and final total range in the orders API. Analyze the SQL query plans and indexes for typical combinations, and extend load tests to cover filtered, paginated history.
- **Catalog search and filtering.** Improve product search relevance and the way search terms and filters work together.
- **Facet counts.** Show how many products match each filter value with the current search and other active filters applied.
- **Additional product filter types.** Extend the supported filter types to cover more product attributes and value shapes.

## Русский

Идеи для дальнейшего развития проекта. Согласованные работы ведутся отдельно в разделе [«Задачи»](README.ru.md#задачи).

- **Серверный поиск и фильтрация истории заказов.** Добавить в API поиск по номеру и фильтры по статусу, периоду оформления и диапазону итоговой суммы. Изучить планы SQL-запросов и индексы для типичных сочетаний условий, расширить нагрузочные тесты истории заказов с фильтрами и пагинацией.
- **Поиск и фильтрация в каталоге.** Улучшить релевантность поиска товаров и совместную работу поисковой строки и фильтров.
- **Количество товаров по значениям фильтров.** Для каждого значения показывать количество подходящих товаров с учётом поискового запроса и других выбранных фильтров.
- **Новые типы фильтров товаров.** Расширить набор поддерживаемых фильтров для разных характеристик и типов значений товаров.
