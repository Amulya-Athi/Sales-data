# Sales-data
This data set is extracted from kaggle website.The name of the data set is sales data. The data contains some missing values, duplicates,so I deleted the missing and duplicate values and converted into date format so that I got cleaned data . 
/* Import CSV into SAS */
proc import datafile="/mnt/data/sales_data.csv"
    out=salesdata
    dbms=csv
    replace;
    guessingrows=max;
run;


2. Identify & Handle Missing Values

You can check missing values first:

/* Count missing values per column */
proc means data=salesdata n nmiss;
run;

/* Optionally drop rows with missing critical columns */
data salesdata_clean;
    set salesdata;
    if cmiss(of all) then delete;   /* deletes rows with any missing */
run;


3. Remove Duplicate Rows

proc sort data=salesdata_clean noduprecs;
    by all;
run;


4. Standardize Text Values

data salesdata_clean;
    set salesdata_clean;
    /* Gender standardization */
    if upcase(gender) in ("M", "MALE") then gender="Male";
    else if upcase(gender) in ("F", "FEMALE") then gender="Female";

    /* Country standardization */
    country = propcase(strip(country));   


5. Convert Date Formats

Assume column = order_date.

data salesdata_clean;
    set salesdata_clean;
    /* Convert string to SAS date */
    order_date_new = input(order_date, ddmmyy10.);  
    format order_date_new ddmmyy10.;
    drop order_date;
    rename order_date_new=order_date;
run;


6. Rename Column Headers

proc datasets lib=work nolist;
    modify salesdata_clean;
    rename
        "Customer Name"n = customer_name
        "Order Date"n   = order_date
        "Sales Amount"n = sales_amount;
quit;

7. Check & Fix Data Types

Example: age as integer, sales_amount as numeric.

data salesdata_clean;
    set salesdata_clean;
    /* Convert age */
    age_num = input(age, best12.);
    drop age;
    rename age_num=age;

    /* Ensure sales_amount is numeric */
    sales_amt_num = input(sales_amount, best12.);
    drop sales_amount;
    rename sales_amt_num=sales_amount;
run;
