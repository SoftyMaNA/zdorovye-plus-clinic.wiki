# Установка и запуск

Требуются PHP 8.3 с PDO MySQL, MySQL 8.0 и Git.

```bash
git clone https://github.com/SoftyMaNA/zdorovye-plus-clinic.git
cd zdorovye-plus-clinic
mysql -u root -p -e "CREATE DATABASE zdorovye_plus CHARACTER SET utf8mb4"
mysql -u root -p zdorovye_plus < sql/schema.sql
mysql -u root -p zdorovye_plus < sql/seed.sql
```

## Настройки подключения
`DB_HOST=127.0.0.1`, `DB_PORT=3306`, `DB_NAME=zdorovye_plus`, `DB_USER=root`. Пароль задаётся переменной окружения `DB_PASSWORD` и не записывается в репозиторий.

macOS/Linux:
```bash
export DB_NAME=zdorovye_plus DB_USER=root
read -s DB_PASSWORD; export DB_PASSWORD
php -S 127.0.0.1:8080 -t public
```

Windows PowerShell:
```powershell
$env:DB_NAME="zdorovye_plus"
$env:DB_USER="root"
$env:DB_PASSWORD=[System.Net.NetworkCredential]::new("",(Read-Host -AsSecureString "MySQL password")).Password
php -S 127.0.0.1:8080 -t public
```

Открыть http://127.0.0.1:8080. Учебный сервер запускается только на локальном адресе. Если используется phpMyAdmin, создать базу `zdorovye_plus`, затем импортировать сначала `sql/schema.sql`, затем `sql/seed.sql`.

## GitHub Desktop
File → Clone repository → URL → адрес репозитория → Clone. Во вкладке Changes проверить изменение файла и выполнить Commit to develop. Push origin отправляет локальные коммиты, Fetch origin получает сведения об удалённых изменениях, Pull origin применяет их. History позволяет просматривать коммиты и diff. Для функциональных изменений создать feature-ветку от develop.