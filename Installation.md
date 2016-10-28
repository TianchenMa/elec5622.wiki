## 1. Install dependencies

Install **Python 3.5** and **pip**.

Install **Django 1.10** using **pip** `pip install django==1.10`.

Download **MySQL 5.6.32** and install on server.

Install **mysqlclient 1.3.9** using **pip** `pip install mysqlclient`.

## 2. Get application

Download or clone [Petmon Go](https://github.com/TianchenMa/elec5622) using **git clone**.

## 3. Configuration

In **elec5622/elec5622/** folder, add your own django configuration to `settings.py`.

## 4. Migrate to Database

In database, create a database named `elec5622`, or the database you named in your `settings.py`.

Under directory **elec5622**(Not elec5622/elec5622), using terminal command `python manage.py makemigrations`.

After successfully make migrations, type `python manage.py migrate`to start migration.

If finished without error, following tables should have been created:

`auth_group`, `auth_group_permission`, `auth_permission`, `django_admin_log`, `django_content_type`, `django_migrations`, `django_session`, `petmon_commodity`, `petmon_pet`, `petmon_relationship`, `petmon_repo`, `petmon_request`, `petmon_user`, `petmon_user_groups`, `petmon_user_user_permossions`

## 5. Start MySQL Event

In MySQL, run `petmon_pet_auto_decrease.sql`.

## 6. Make Super User

Under directory **elec5622**(Not elec5622/elec5622), using terminal command `python manage.py makesuperuser` to create a super user for your Petmon Go.

## 7. Run!

Under directory **elec5622**(Not elec5622/elec5622), using terminal command `python manage.py runserver` to finish building your own Petmon Go!