# Welcome to the serverless-php-in-aws wiki!
## Introduction
This project started as a simple guide to producing PHP Lambda functions in AWS.  However, as reaserch progressed, I realised there was scope for more than just a guide.

The [original purpose](https://en.wikipedia.org/wiki/PHP) of PHP was to enhance static HTML pages to produce interactive/dynamic Web Applications.  Achieving this has always required an active component (server side) to execute the PHP code and render the dynamic portions of the HTML page being requested.

This requirement has always resulted in financial overheads associated with running/securing/maintaining compute resource on the back end.  Don't forget the [capacity planning](https://en.wikipedia.org/wiki/Capacity_planning) usually required to calculate/estimate the size of the resource needed to serve the sites traffic loads.

So along comes AWS with their [Lambda](https://en.wikipedia.org/wiki/AWS_Lambda) service, offering the ability to define functions in code that can be executed in a serverless environment.  Simply write the code, call the function and AWS does the rest!  No more dedicated/virtual servers sat running 24x7 waiting to serve requets, the serverless environment provides "On Demand" compute in a [pay as you go](https://aws.amazon.com/lambda/pricing/) model.

Lambda supports a number of [language runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) by default and PHP is not one of them.  Now that AWS provides a [Lambda Runtime Interface](https://docs.aws.amazon.com/lambda/latest/dg/runtimes-api.html) for PHP and with the [addition](https://aws.amazon.com/blogs/aws/new-for-aws-lambda-use-any-programming-language-and-share-common-components/) of [Layers](https://docs.aws.amazon.com/lambda/latest/dg/configuration-layers.html) we can create a PHP binary in Lambda to execute our functions.
## Roadmap
1. Create guide to hosting static pages in AWS S3 using JavaScript to call PHP Lambda functions generating dynamic content.
2. Create PHP application to generate and publish static pages to S3.
3. Modify application to manage supporting PHP functions in Lambda. 