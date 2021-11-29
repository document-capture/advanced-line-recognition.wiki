## Line validation type
The line validation is very important during line recognition and is automatically executed during the document capture process.
If a line is identified as **not valid** the whole table line is ignored/deleted and you will not see any result in the document capture card.

On the Document Capture template card you can select the line validation type from the following options:
1. Default template codeunit
2. Advanced Line Recognition

![Line validation type on Template card](https://github.com/document-capture/advanced-line-recognition/blob/master/media/images/Template_Card_Line_validation_type.png)

Both options differ only in one important point.

Using the option **default line validation** (codeunit) the system will mark a line only as valid when it captured/identified **_at least_** one of the following field values:
* LineAccountNo (No.)
* LineDescription (Description)
* Quantity 
* UnitCost (Unit cost)
* LineAmount (Line amount)
* DiscPct (Discount %)
* DiscAmount (Discount amount)

Using the option **Advanced Line Recognition** the system will mark a line only as valid, when _**all fields with option required=Yes**_ are found.