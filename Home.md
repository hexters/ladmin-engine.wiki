# ⚙️ Ladmin Engine

Follow the steps below to get started faster! Add the repository by running the command below.

```bash
composer require ladmin/engine
```

Follow the installation
```
php artisan ladmin:install
```

Run migrate and seed, to install ladmin database tables
```bash
php artisan migrate --seed
```

Create Datatables
```
php artisan module:make-datatable ArticleDatatables --module=Blog
```

Create Menu
```
php artisan module:make-menu PostMenu --module=Blog
```

Create Search
```
php artisan module:make-search ArticleSearch --module=Blog
```

Publish your module
```
php artisan module:publish Blog
```
# Completed Command
View complete [Documentation here](https://github.com/hexters/laramodule)
