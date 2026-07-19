# BIKE_STORE

سكريبت SQL Server لإنشاء قاعدة بيانات متجر دراجات وتعبئتها بالبيانات.

## الكويريز المستخدمة

- `CREATE DATABASE` لإنشاء قاعدة البيانات
- `ALTER DATABASE` لضبط إعداداتها
- `CREATE TABLE` لإنشاء 9 جداول
- `INSERT INTO` لإدخال البيانات

## الجداول

brands (1), categories, customers, products, stores, staffs, stocks, orders, order_items

## البيانات

- 1,445 عميل
- 321 منتج
- 1,615 طلب
- 4,722 عنصر طلب
- 939 سجل مخزون
- 3 فروع، 10 موظفين

## ملاحظة

مفيش Primary/Foreign Keys في السكريبت، الربط بين الجداول منطقي فقط.

## التشغيل

افتح `script.sql` في SSMS ونفّذه.
