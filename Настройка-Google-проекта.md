* Зайдите [сюда](https://console.cloud.google.com/iam-admin/settings)
* Выберите нужный проект
* [Тык](https://console.cloud.google.com/apis/dashboard?hl=ru)

* [Страница создания Oauth](https://console.cloud.google.com/auth/overview?hl=ru)
* [Создание](https://console.cloud.google.com/auth/overview/create?hl=ru)

* App Information
  * App Name - имя страницы Oauth
  * User support mail - ваша почта
  * Нажмите Next
* Audience
  * Выберите External. Это важно!
  * Нажмите Next
* Contact Information
  * Email Adresses - ваша почта, куда будут приходить уведомления
  * Нажмите Next
* Finish
  * I agree - подтвердите
* Нажмите Create

* Перейдите [сюда](https://console.cloud.google.com/auth/overview?hl=ru), если вас не перебросило
* Metrics
  * You haven't configured any OAuth clients for this project yet
    * Нажмите **Create Oauth Client**, или [Create OAuth client](https://console.cloud.google.com/auth/clients/create?hl=ru)
  * Create OAuth client ID
    * **Application Type** - Web Application. Это важно!
    * **Name** - Имя
      * Выберите любое, или оставьте дефолт
    * **Authorized redirect URIs** - Редирект ссылка
      * Нажмите Add URI и введите ссылку
  * Нажмите Create
  * Вы увидите экран **OAuth client created**
  * Скопируйте **Client ID**/Скачайте JSON файл, нажав **Download JSON**
  * Если вы не скачивали JSON, то подождите создания клиента, и после перейдите [сюда](https://console.cloud.google.com/auth/clients), если вас не перебросило
  * Откройте созданный клиент, нажав кнопку-карандаш справа, или тыкните имя клиента, затем в правом нижнем углу скопируйте **Client Secret**

* Перейдите [сюда](https://console.cloud.google.com/auth/audience)
* Test users
  * Add Users
  * Введите email аккаунта, на котором вы создали проект
  * Save