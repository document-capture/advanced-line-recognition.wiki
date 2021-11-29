## About the solution

The solution is extending Document Capture to recognize documents with a complex line structure that cannot been processed by Document Capture.

This documentation has the purpose to explain the differences between the basic (default) line recognition and the advanced line recognition and how to set it up. This document will not describe the way how to setup the basic line recognition for a document.

## Understand functionality of basic line recognition

Document Capture is able to recognize documents with lines by default but with some limitations an user should be aware of. To get the advanced line recognition working it&#39;s important to understand the basic functionality first.

### Requirements of basic line recognition

For Document Capture to identify line-based data in the document, the following requirements must be met:

- the values must be placed in separate columns in tabular form. Each column can then be read out via its own template fields and configured as required via rules, field translations, etc.
- Line based data are all in one line and not staggered over several lines:

If the requirements are met Document Capture can easily find all information in the document like in the following example:


![Simple document with default line recognition](https://github.com/document-capture/advanced-line-recognition/blob/master/media/images/Simple-document-with-default-line-recognition.png)

Figure 1 - Simple document for basic line recognition

If the requirements are not met and the information of each invoice/document line is staggered over different lines you won&#39;t be able to get a result.

The following figure shows one document line of an invoice that cannot be processed with basic line recognition:

![Documentation cannot be recognized by basic line recognition](https://github.com/document-capture/advanced-line-recognition/blob/master/media/images/Complex-document-with-default-line-recognition.png)

Figure 2 - Documentation cannot be recognized by basic line recognition

### How to capture lines with Document Capture

This documentation is not intended to explain the training of basic line recognition.

As a Continia partner you can use Continia learn to find a guide that describes the concept:

[https://continia.docebosaas.com/learn/course/41/play/439:392/basic-line-recognition](https://continia.docebosaas.com/learn/course/41/play/439:392/basic-line-recognition)

Or visit the Continia youtube channel:

[Recognize lines in PDF invoices - YouTube](https://www.youtube.com/watch?v=GNSPMLywv4E)