# Storefront / Витрина интернет-магазина

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [English](#english)
  - [Catalog, search, filters, and pagination](#catalog-search-filters-and-pagination)
  - [Product details](#product-details)
  - [Guest cart](#guest-cart)
  - [Sign-in and registration](#sign-in-and-registration)
  - [Moving the guest cart after sign-in](#moving-the-guest-cart-after-sign-in)
  - [Account cart](#account-cart)
  - [Checkout](#checkout)
  - [Order confirmation](#order-confirmation)
  - [Order history](#order-history)
  - [Order details](#order-details)
- [Русский](#%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)
  - [Каталог, поиск, фильтры и пагинация](#%D0%BA%D0%B0%D1%82%D0%B0%D0%BB%D0%BE%D0%B3-%D0%BF%D0%BE%D0%B8%D1%81%D0%BA-%D1%84%D0%B8%D0%BB%D1%8C%D1%82%D1%80%D1%8B-%D0%B8-%D0%BF%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0%D1%86%D0%B8%D1%8F)
  - [Детальная страница товара](#%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0)
  - [Гостевая корзина](#%D0%B3%D0%BE%D1%81%D1%82%D0%B5%D0%B2%D0%B0%D1%8F-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D0%B0)
  - [Вход и регистрация](#%D0%B2%D1%85%D0%BE%D0%B4-%D0%B8-%D1%80%D0%B5%D0%B3%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%86%D0%B8%D1%8F)
  - [Перенос гостевой корзины после входа](#%D0%BF%D0%B5%D1%80%D0%B5%D0%BD%D0%BE%D1%81-%D0%B3%D0%BE%D1%81%D1%82%D0%B5%D0%B2%D0%BE%D0%B9-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D1%8B-%D0%BF%D0%BE%D1%81%D0%BB%D0%B5-%D0%B2%D1%85%D0%BE%D0%B4%D0%B0)
  - [Корзина аккаунта](#%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D0%B0-%D0%B0%D0%BA%D0%BA%D0%B0%D1%83%D0%BD%D1%82%D0%B0)
  - [Оформление заказа](#%D0%BE%D1%84%D0%BE%D1%80%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%BA%D0%B0%D0%B7%D0%B0)
  - [Подтверждение заказа](#%D0%BF%D0%BE%D0%B4%D1%82%D0%B2%D0%B5%D1%80%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%BA%D0%B0%D0%B7%D0%B0)
  - [История заказов](#%D0%B8%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F-%D0%B7%D0%B0%D0%BA%D0%B0%D0%B7%D0%BE%D0%B2)
  - [Детальная страница заказа](#%D0%B4%D0%B5%D1%82%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-%D0%B7%D0%B0%D0%BA%D0%B0%D0%B7%D0%B0)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## English

### Catalog, search, filters, and pagination

Open **Catalog** from the store header. Enter a search term in the header or narrow the results by category, price range, and availability. Select **Apply** to update the results or **Reset** to clear the filters. The price range checks the product's available prices, so the price shown on a product card can differ from the matching price. Use the pagination below the results to move through the catalog. Search, filters, and page are kept in the URL.

![Catalog and filter panel in Dev](images/frontend/storefront/catalog.jpg)

![Search results filtered for in-stock products](images/frontend/storefront/catalog-search-filters.jpg)

![Second page of the filtered results](images/frontend/storefront/catalog-pagination.jpg)

### Product details

Open a product from the catalog to see its name, image, price, availability, and description where these data are available. When the product can be purchased, add it to the cart from its page. The product page reflects the quantity already saved in the cart.

![Product details in Dev](images/frontend/storefront/product.jpg)

### Guest cart

Add a product while signed out and open the cart from the store header. On the full cart page, change the quantity and save it, or remove a product. The browser keeps the guest cart. Sign in to proceed to checkout.

![Guest cart with one product](images/frontend/storefront/guest-cart.jpg)

### Sign-in and registration

Sign in with an existing account using its email and password. The sign-in form uses Turnstile. If you came from the guest cart, the sign-in flow returns you to the cart. The registration route has a form scaffold. Creating a customer account through the storefront is currently unavailable.

![Sign-in form in Dev](images/frontend/storefront/login.jpg)

![Registration form scaffold in Dev](images/frontend/storefront/registration-placeholder.jpg)

### Moving the guest cart after sign-in

If you sign in with products in the guest cart, open the full cart to choose what to do with them. You can merge available products into the account cart, replace the account cart with the guest cart, or keep the account cart and leave guest products for later. The storefront validates availability before replacing the account cart. Products that could not be transferred remain in the guest cart.

![Guest cart and account cart with transfer options](images/frontend/storefront/guest-cart-transfer.jpg)

### Account cart

Review the products and estimated total on the full cart page. Save quantity changes or remove products before selecting **Checkout**. The cart shows 10 positions per page and the estimate covers all positions.

![Account cart with products and an estimated total](images/frontend/storefront/account-cart.jpg)

### Checkout

Open checkout from a nonempty account cart. Review the products and estimated total, then select **Create order**. You can edit quantities and remove products on this screen. The estimate updates after a saved change. Pending saves or unsaved quantities anywhere in the cart prevent order creation. Payment and delivery are currently unavailable in checkout.

![Checkout with editable products and an estimated total](images/frontend/storefront/checkout.jpg)

### Order confirmation

After creation, checkout shows the order number, status, and a read-only list of purchased products at their saved prices. Select **Open order** to go to the permanent order page, or return to the catalog.

![Confirmation for test order 200289](images/frontend/storefront/order-confirmation.jpg)

### Order history

Open **My orders** from the account menu. Each row shows the number, order date and time in the browser's time zone, status, and final total. Expand a row to see a preview of up to 10 positions. An ellipsis indicates more positions. Use the details link for the complete order. History pagination is stored in the URL as `ordersPage`.

![Order history with an expanded product preview](images/frontend/storefront/order-history.jpg)

### Order details

Open an order from history or the confirmation page. The page shows the status, date and time, subtotal, discount, final total, and the complete read-only list of products. Product names and images come from the snapshots saved at the time of purchase. The item list shows 10 positions per page and uses `orderItemsPage` in the URL.

![Order details with totals and purchased products](images/frontend/storefront/order-detail.jpg)

## Русский

### Каталог, поиск, фильтры и пагинация

Откройте **«Каталог»** в шапке магазина. Введите запрос в строку поиска или уточните выдачу по разделу, диапазону цен и наличию. Кнопка **«Применить»** обновляет выдачу, **«Сбросить»** очищает фильтры. Диапазон учитывает доступные цены товара, поэтому цена в карточке может отличаться от цены, по которой товар попал в выдачу. Под товарами можно выбрать страницу. Поисковый запрос, фильтры и номер страницы сохраняются в URL.

![Каталог и панель фильтров в Dev](images/frontend/storefront/catalog.jpg)

![Результаты поиска с фильтром наличия](images/frontend/storefront/catalog-search-filters.jpg)

![Вторая страница отфильтрованных результатов](images/frontend/storefront/catalog-pagination.jpg)

### Детальная страница товара

Откройте товар из каталога, чтобы увидеть его название, фото, цену, наличие и описание, если эти данные доступны. Если товар можно купить, добавьте его в корзину прямо со страницы. Там же видно количество, уже сохранённое в корзине.

![Детальная страница товара в Dev](images/frontend/storefront/product.jpg)

### Гостевая корзина

Добавьте товар без входа и откройте корзину из шапки магазина. На полной странице корзины можно сохранить новое количество или удалить товар. Гостевая корзина хранится в браузере. Для оформления заказа войдите в аккаунт.

![Гостевая корзина с одним товаром](images/frontend/storefront/guest-cart.jpg)

### Вход и регистрация

Для входа укажите почту и пароль существующего аккаунта. Форма использует Turnstile. При переходе на вход из гостевой корзины витрина возвращает в корзину. На странице регистрации есть заготовка формы. Создание аккаунта через витрину пока недоступно.

![Форма входа в Dev](images/frontend/storefront/login.jpg)

![Заготовка формы регистрации в Dev](images/frontend/storefront/registration-placeholder.jpg)

### Перенос гостевой корзины после входа

Если при входе в гостевой корзине были товары, откройте полную страницу корзины и выберите, как с ними поступить. Можно объединить доступные позиции с корзиной аккаунта, заменить её гостевой корзиной или сохранить корзину аккаунта и оставить гостевые позиции на потом. Перед заменой витрина проверяет наличие товаров. Позиции, которые не удалось перенести, остаются в гостевой корзине.

![Гостевая корзина и корзина аккаунта с вариантами переноса](images/frontend/storefront/guest-cart-transfer.jpg)

### Корзина аккаунта

Проверьте товары и предварительную сумму на полной странице корзины. Здесь можно сохранить новое количество или удалить товар перед переходом к оформлению. На одной странице видно до 10 позиций, а итог учитывает всю корзину.

![Корзина аккаунта с товарами и предварительным итогом](images/frontend/storefront/account-cart.jpg)

### Оформление заказа

Перейдите к оформлению из непустой корзины аккаунта. Проверьте товары и предварительную сумму и нажмите **«Создать заказ»**. Здесь можно изменить количество и удалить товар. Предварительный итог обновляется после сохранения. Пока идёт сохранение или на любой странице осталось несохранённое количество, кнопка создания заказа недоступна. Оплата и доставка в текущем оформлении недоступны.

![Checkout с редактируемым составом и предварительным итогом](images/frontend/storefront/checkout.jpg)

### Подтверждение заказа

После создания заказа витрина показывает его номер, статус и список купленных товаров с сохранёнными ценами и количеством. Состав доступен для просмотра. Кнопка **«Открыть заказ»** ведёт на постоянную страницу заказа. Также можно вернуться в каталог.

![Подтверждение тестового заказа №200289](images/frontend/storefront/order-confirmation.jpg)

### История заказов

Откройте **«Мои заказы»** в меню аккаунта. В каждой строке видны номер, дата и время оформления в часовом поясе браузера, статус и итоговая сумма. При раскрытии строки показываются до 10 позиций. Многоточие означает, что позиций больше. Полный состав открывается по ссылке **«Подробнее о заказе»**. Номер страницы истории сохраняется в URL в параметре `ordersPage`.

![История заказов с раскрытым составом](images/frontend/storefront/order-history.jpg)

### Детальная страница заказа

Откройте заказ из истории или со страницы подтверждения. Здесь видны статус, дата и время, сумма до скидки, скидка, итог и полный состав для просмотра. Названия и изображения берутся из снимков товаров, сохранённых при покупке. Состав разбит по 10 позиций, его страница сохраняется в URL в параметре `orderItemsPage`.

![Детальная страница заказа с итоговыми суммами и составом](images/frontend/storefront/order-detail.jpg)
