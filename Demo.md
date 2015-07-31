## Overview of the data

Here, we have some messy data.  We have a "product information" dataset and have got several "product review" datasets.  The product information dataset is missing some critical information, and the product review datasets have different schemas... and some mistyped data too, but let's leave that off for now.

![](https://github.com/sophieyoung717/mimir/blob/master/data.png)

## Loading the data

**Drag CSV files into the database**

I have product data in my database already. I've just loaded the ratings data into my database, creating some new tables.  A few things just happened transparently.  In order to build the tables, Mimir needed some type and schema information.  It got attribute names from the CSV header line, but has no type information.  

* Ratings1(pid, rating, review_ct)

* Ratings2(pid, evaluation, num_ratings)

**Show the loaded tables**

Still, it was able to make some educated guesses.  It currently thinks that **XXXAttributeXXX** is a **XXXTypeXXX**, based on the contents of the column.  When we query the data, it will try to cast all of the data in that field to the type it guessed... I hope it guessed right.  

```
CREATE LENS typedratings1 AS SELECT * FROM Ratings1 
WITH TYPE_INFERENCE(null);
```

```
CREATE LENS typedratings2 AS SELECT * FROM Ratings2 
WITH TYPE_INFERENCE(null);
```

Then the tables were created in the database, they look like:
 
* typedratings1(pid number, rating number, review_ct number)

* typedratings2(pid number, evaluation number, num_ratings number)

## Cleaning the data

We know a few things about the dataset.  We know that the product dataset is missing some attributes, and we know that the product review datasets need to be linked together under a common schema.  Let's handle these one at a time.

**Create a Domain-Constraint-Repair lens for the product table**

```
CREATE LENS SaneProduct AS SELECT * FROM Product
WITH MISSING_VALUE( category string NOT NULL,brand string NOT NULL );
```

We just cleaned the product dataset.  Magic, right?

**Create a Schema-Matching lens for the product review dataset(s)**

```
CREATE LENS Matched AS SELECT * FROM typedratings2
WITH SCHEMA_MATCHING ( pid, string, rating, float, review_ct, float);
```

We just merged the review datasets.  The database is making some assumptions about how to merge things together.  These are best-guess efforts, so I really hope that none of them turn out wrong...

## Querying the data

Ok.  Let's say I want to put together a promotion... I want to find some of the most highly reviewed phones we have to offer.  

**Run a simple join query**

```
create lens finaldata as SELECT * FROM typedratings1, product where typedratings1.pid = product.id with missing_value('rating')
```


```

SELECT p.pid, p.category, r.rating, r.review_ct
FROM typedratings1 r JOIN Product p
WHERE p.category IN (`phone',`TV') OR r.rating > 4;
```

Cool.  Results... oh, but wait, what are these star records?  

![](https://github.com/sophieyoung717/mimir/blob/master/result.png)

**Mouseover**

Oh... this result is based on a guess about rating in the product data.  And this one is based on a guess about the type of product, and this one on the review...  

## Fixing the data

**Demo the 'fix' button**