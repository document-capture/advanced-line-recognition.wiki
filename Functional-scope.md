The Advanced line recognition adds different functionality to Document Capture that is explained in this article.

## Concept of Advanced line recognition

The main difference to the basic line recognition is, that the Advanced line recognition will automatically try to find the area of the beginning and ending of an e.g. invoice line with multiple lines:

![Complex invoice with the marked areas of three invoice lines
](https://github.com/document-capture/advanced-line-recognition/blob/master/media/images/03%20Complex%20invoice%20with%20the%20marked%20areas%20of%20three%20invoice%20lines.png)

Figure 3 - Complex invoice with the marked areas of three invoice lines

All methods, that will be described on the next pages will use/need this identified area to find the field values.

## Before using the Advanced line recognition

Before you can start training line fields to use Advanced line recognition functionality you must make sure to **identify**** at ****least one field** per invoice line with the basic line recognition.

![Line with mandatory fields found](https://github.com/document-capture/advanced-line-recognition/blob/master/media/images/04%20Mandatory-fields-found.png)