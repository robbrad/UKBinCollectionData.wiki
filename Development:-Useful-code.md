# Useful code
A page for useful code snippets to aid the development of scrapers. These aren't standards by any means, more answers for problems that have come up in the past.

Please use [fenced code blocks](https://www.markdownguide.org/extended-syntax/#fenced-code-blocks) for sample code.

## Ordering bin collections
Problem: Returned collection dates are out of order/need ordering.
Solution: Add each collection into a list, then call sorted() to order them correctly.

1. Add a collections list:
```python
collections = []
```
2. Call datetime.strptime to parse the date text to a DateTime, then add to a tuple (type, date) and add to the list:
```python
bin_collection = datetime.strptime(date_text, "%d %m %Y %H:%M")

if bin_collection.date() >= datetime.now().date():
    collections.append((bin_type, bin_collection))
```
3. Call sorted(), then loop through the newly sorted collection:
```python
ordered_data = sorted(collections, key=lambda x: x[1])

for item in ordered_data:
    dict_data = {"type": item[0], "collectionDate": item[1].strftime(date_format)}
    data["bins"].append(dict_data)
```

## Adding years to dates
Problem: Sometimes, sites will come in a `day, date month` format (e.g. Wednesday, 29th November). If this is parsed, the year will be incorrect.
Solution: Add in the current year, but also check if the date needs to be next year.

1. Import the following packages and get the current date:
```python
from dateutil.relativedelta import relativedelta

curr_date = datetime.today()
```
2. Parse the collection date, adding in the current year. The following code will parse a date like `Wednesday, 29th November` to `29/11/2023`:
```python
datetime.strptime(remove_ordinal_indicator_from_date_string(date_text.strip()), "%A, %d %B").replace(year=curr_date.year)
```
3. Sometimes a date needs to be rolled to the next year (i.e. if its December and the data returns a January date), which is a simple check:
```python
if curr_date.month == 12 and bin_date.month == 1:
    bin_date = bin_date + relativedelta(years=1)
```