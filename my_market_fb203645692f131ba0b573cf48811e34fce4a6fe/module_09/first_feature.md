# 🥇 My first feature

  
[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }

## 📋 My listings

```csv
id,side,what,description,when,price,unit,by,taken_by
s1,offer,UWM STAT 215 review,Walk through hypothesis testing exercises tonight,Tonight 20:00,15,dollars,Elena,
s2,request,UWM STAT 215 review,Help on tonight statistics assignment before midnight,Tonight 20:00,18,dollars,Marcus,
s3,offer,ECON 103 problem set,Walk through elasticity questions before midnight,Tonight 21:00,20,dollars,Sarah,
s4,request,ECON 103 problem set,Need thirty minutes on tonight elasticity problem set,Tonight 21:00,10,dollars,David,
s5,offer,COMM 101 speech rehearsal,Run through your five minute presentation twice,Tonight 19:30,30,minutes,Jordan,
s6,request,MATH 105 formula sheet,Summary of core algebra formulas for exam week,Tonight 22:00,1,knowledge,Chloe,
```
{: .dataset #listing }

[My listings](#)
{: .datagrid source="listing" #my_list columns="what, side, when, price, unit, by, taken_by" height="230" }

[One listing](#)
{: .form master="my_list" #one_listing editable="true" title="📝 One listing — pick it in the list" }

## 🧪 My proof

```gherkin
Feature: My first feature
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::
    Then I see its listings
    :::python
    assert self.list.row_count > 0, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    takers: list = [str(t or "").strip() for t in self.list.source.values("taken_by")]
    assert takers, "your list is empty — ask Bill for your listings, page 2"
    assert "" in takers, "every listing is taken already"
    self.list.select(takers.index("") + 1)
    :::
    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::
    Then it is taken
    :::python
    assert str(self.list.row.taken_by or "").strip(), "the listing is still open — your button wrote no name (signed in?)"
    :::
```
{: .feature #feature_01 visible="true" status="pending" }

