Copyright (C)  2015  ITWorx.
    
Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3
or any later version published by the Free Software Foundation;
with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
A copy of the license is included in the section entitled "GNU
Free Documentation License".

--------------------------------------------------------------------------------

# TOC
1. [E-001 Search Best Price](#e-001-search-best-price)
  1. [S-001 Select Search Area](#s-001-select-search-area)
  2. [S-002 Find all Product by Name in Selected Search Area](#s-002-find-all-product-by-name-in-selected-search-area)
  3. [S-003 Select a Product by Name in Selected Search Area](#s-003-select-a-product-by-name-in-selected-search-area)
  4. [S-004 Select a Product by Barcode in Selected Search Area](#s-004-select-a-product-by-barcode-in-selected-search-area)
  5. [S-005 View Store Location of Selected Product](#s-005-view-store-location-of-selected-product)
2. [E-002 Submit a Price](#e-002-submit-a-price)
  1. [S-006 Select Store](#s-006-select-store)
  2. [S-007 Find all Product by Name in Store](#s-007-find-all-product-by-name-in-store)
  3. [S-008 Select a Product by Name in Store](#s-008-select-a-product-by-name-in-store)
  4. [S-009 Select a Product by Barcode in Store](#s-009-select-a-product-by-barcode-in-store)
  5. [S-010 Submit Price of Selected Product](#s-010-submit-price-of-selected-product)
3. [E-003 Verify a Price](#e-003-verify-a-price)

--------------------------------------------------------------------------------

# Epics
## E-001 Search Best Price
As [Bakiza](Personas#bakiza), I want to search for the best (cheapest) price of a certain product in a specified area so that I can go to that store in the specified area and buy the product.

## E-002 Submit a Price
As [Bakiza](Personas#bakiza), I want to submit the price of a certain product I found in a certain store so that other visitor can benefit from this price while searching for best (cheapest) price.

## E-003 Verify a Price
As [Gom3a](Personas#gom3a), I want to verify prices submitted by others so that other users can be assured that product prices are correct.

--------------------------------------------------------------------------------

# Stories
## S-001 Select Search Area
As [Bakiza](Personas#bakiza), I want to select an area on a map so that I can search for a product with best (cheapest) price in this area. 
### Acceptance Criteria
- There is a map in the page.
- The user is able to drag the map to find an area.
- The user is able to zoom in and out of the map.
- The user is able to click to select a location (latitude and longitude)

## S-002 Find all Product by Name in Selected Search Area
As [Bakiza](Personas#bakiza), I want to find all product containing some text in their name so that I can select one of them to see its best (cheapest) price and its store location in the selected search area.
### Acceptance Criteria
- The user is able to enter a product name (in an auto-complete text box).
- The user is able to get results relevant (contains the product name) to his search in the selected search area.
- Only top (relevant) 10 results are displayed.

## S-003 Select a Product by Name in Selected Search Area
As [Bakiza](Personas#bakiza), I want to select a product from the products returned from [S-002 Find all Product by Name in Selected Search Area](#s-002-find-all-product-by-name-in-selected-search-area) so that I can see its best (cheapest) price and its store location in the selected search area.
### Acceptance Criteria
- The user is able to select a product from the products returned from [S-002 Find all Product by Name in Selected Search Area](#s-002-find-all-product-by-name-in-selected-search-area).

## S-004 Select a Product by Barcode in Selected Search Area
As [Bakiza](Personas#bakiza), I want to select a product using its [barcode](http://en.wikipedia.org/wiki/Barcode) especially [UPC-A](http://en.wikipedia.org/wiki/Universal_Product_Code) so that I can see its best (cheapest) price and its store location in the selected search area.

## S-005 View Store Location of Selected Product 
As [Bakiza](Personas#bakiza), I want to see the store location of the selected product and its price on a map so that I can go to the store and buy the product.
### Acceptance Criteria
- The user is able to see the best (cheapest) store for the selected product in the selected area.
- The user is able to see the store information.
- The user is able to see the product information.

## S-006 Select Store
As [Bakiza](Personas#bakiza), I want to select a store on a map so that I can submit a new price for a product I found in that store.

## S-007 Find all Product by Name in Store
As [Bakiza](Personas#bakiza), I want to find all product containing some text in their name so that I can select one of them to submit its price for the selected store.

## S-008 Select a Product by Name in Store
As [Bakiza](Personas#bakiza), I want to select a product from the products returned from [S-007 Find all Product by Name in Store](#s-007-find-all-product-by-name-in-store) so that I can submit its price for the selected store.

## S-009 Select a Product by Barcode in Store
As [Bakiza](Personas#bakiza), I want to select a product using its [barcode](http://en.wikipedia.org/wiki/Barcode) especially [UPC-A](http://en.wikipedia.org/wiki/Universal_Product_Code) so that I can submit its price for the selected store.

## S-010 Submit Price of Selected Product
As [Bakiza](Personas#bakiza), I want to submit the price of the selected product and its selected store on a map so that other visitor can benefit from this price while searching for best (cheapest) price.