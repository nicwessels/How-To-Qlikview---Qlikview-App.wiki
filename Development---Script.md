# Day 1

First Back End Script

SET ThousandSep=' ';
SET DecimalSep='.';
SET MoneyThousandSep=' ';
SET MoneyDecimalSep=',';
SET MoneyFormat='R # ##0,00;R-# ##0,00';
SET TimeFormat='hh:mm:ss TT';
SET DateFormat='YYYY/MM/DD';
SET TimestampFormat='YYYY/MM/DD hh:mm:ss[.fff] TT';
SET MonthNames='Jan;Feb;Mar;Apr;May;Jun;Jul;Aug;Sep;Oct;Nov;Dec';
SET DayNames='Mon;Tue;Wed;Thu;Fri;Sat;Sun';

LOAD Continent,
     Country,
     City
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\Geo.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);



# Day 2 New Scirpt for new dummy data

SET ThousandSep=' ';
SET DecimalSep='.';
SET MoneyThousandSep=' ';
SET MoneyDecimalSep=',';
SET MoneyFormat='R # ##0,00;R-# ##0,00';
SET TimeFormat='hh:mm:ss TT';
SET DateFormat='YYYY/MM/DD';
SET TimestampFormat='YYYY/MM/DD hh:mm:ss[.fff] TT';
SET MonthNames='Jan;Feb;Mar;Apr;May;Jun;Jul;Aug;Sep;Oct;Nov;Dec';
SET DayNames='Mon;Tue;Wed;Thu;Fri;Sat;Sun';


LOAD Continent, 
     Country, 
     City
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\Geo.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);

LOAD [Row ID], 
     [Order ID], 
     [Order Date], 
     [Order Priority], 
     [Order Quantity], 
     Sales, 
     Discount, 
     [Ship Mode], 
     Profit, 
     [Unit Price], 
     [Shipping Cost], 
     [Customer Name], 
     Province, 
     Region, 
     [Customer Segment], 
     [Product Category], 
     [Product Sub-Category], 
     [Product Name], 
     [Product Container], 
     [Product Base Margin], 
     [Ship Date],
     left(Date([Ship Date]),4)     as [Ship Year],
     mid(Date([Ship Date]),6,2)    as [Ship Month],
     left(Date([Order Date]),4)    as [Order Year],
     mid(Date([Order Date]),6,2)   as [Order Month]
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\How To Use Sales Data.xls]
(biff, embedded labels, table is Orders$);


# Day 3

SET ThousandSep=' ';
SET DecimalSep='.';
SET MoneyThousandSep=' ';
SET MoneyDecimalSep=',';
SET MoneyFormat='R # ##0,00;R-# ##0,00';
SET TimeFormat='hh:mm:ss TT';
SET DateFormat='YYYY/MM/DD';
SET TimestampFormat='YYYY/MM/DD hh:mm:ss[.fff] TT';
SET MonthNames='Jan;Feb;Mar;Apr;May;Jun;Jul;Aug;Sep;Oct;Nov;Dec';
SET DayNames='Mon;Tue;Wed;Thu;Fri;Sat;Sun';

LOAD Continent, 
     Country, 
     City
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\Geo.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);

LOAD [Row ID], 
     [Order ID], 
     [Order Date], 
     [Order Priority], 
     [Order Quantity], 
     Sales, 
     Discount, 
     [Ship Mode], 
     Profit, 
     [Unit Price], 
     [Shipping Cost], 
     [Customer Name], 
     Province, 
     Region, 
     [Customer Segment], 
     [Product Category], 
     [Product Sub-Category], 
     [Product Name], 
     [Product Container], 
     [Product Base Margin], 
     [Ship Date],
     date([Ship Date],'DD/MM/YYYY')as [day], 
     left(Date([Ship Date]),4)     as [Ship Year],
     mid(Date([Ship Date]),6,2)    as [Ship Month],
     left(Date([Order Date]),4)    as [Order Year],
     mid(Date([Order Date]),6,2)   as [Order Month]
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\How To Use Sales Data.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);

[DATES]:
LOAD day, 
     julian_wk        as Week, 
     julian_mnth      as Month,
     julian_yr        as Year, 
     Text(Date(Date#('15'&'/'&julian_mnth&'/'&julian_yr,'DD/MM/YYYY'),'MMM - YYYY')) as [Month Year],
     Date(Date#('15'&'/'&julian_mnth&'/'&julian_yr,'DD/MM/YYYY'),'MMM - YYYY') as [Month Year Date],
     ldom,
     'Calendar'       as [Calendar Type]
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\dim_date.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);

Concatenate (DATES)
LOAD day, 
     fin_wk        as Week, 
     fin_mnth      as Month,
     fin_yr        as Year, 
     Text(Date(Date#(ldom,'DD/MM/YYYY')-5,'MMM - YYYY')) as [Month Year],
     Date(Date#(ldom,'DD/MM/YYYY')-5,'MMM - YYYY') as [Month Year Date],
     ldom,
     'Financial'   as [Calendar Type]
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\dim_date.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);

 Concatenate (DATES)
LOAD day, 
     plan_wk        as Week, 
     plan_mnth      as Month,
     plan_yr        as Year, 
     Text(Date(Date#(ldom,'DD/MM/YYYY')-5,'MMM - YYYY')) as [Month Year],
     Date(Date#(ldom,'DD/MM/YYYY')-5,'MMM - YYYY') as [Month Year Date],
     ldom,
     'Planning'     as [Calendar Type]
FROM
[C:\Users\nicholaw\Desktop\Thesis Work\App\dim_date.csv]
(txt, codepage is 1252, embedded labels, delimiter is ',', msq);