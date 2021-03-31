# EML-CTS Setup, Run, and Drive

The Energy Mashup Lab has published a number of development videos on [The Lab's YouTube Channel](https://www.youtube.com/channel/UCQHo-gktI0BMnrB3zSJBYQQ). We recommend subscribing to the channel for updates. The *Develop and Use* playlist will help you set up run and drive the applications.

## Background

See [EML-CTS -- Adaptable Open Source Energy -- Technical Overview](https://www.youtube.com/watch?v=iF_FmQbHE6Y) on YouTube.

An offer to buy or sell in EML-CTS is called a *Tender*. In Parity, it's called an *Order*. 

EML-CTS is comprised of three interacting applications:

* **eml-cts.jar** is the software that provides user agents (TEUAs) which send messages through a Local Market Agent to the Local Market Manager, thence to the Local Market 
* **parity-client.jar** is the client part of Parity Trading, and connects to the market matching engine. It provides a text-based front end, so as you run the application you can see outstanding orders and the trades that have taken place.
* **parity-system.jar** is the matching engine that takes tenders (offers to buy or sell) as parityn *orders*, and when a match takes place creates a *trade*. Two tenders match when the instrument is the same (time interval and product), the maximum buy price is greater than the minimum sell price, and the quantities are compatible.

## Setup for Execution
We strongly recommend you follow the setup instructions in [Running EML CTS - Part 1 - Setup](https://www.youtube.com/watch?v=w2fFl6bwDrs). Following those directions helps you avoid common errors, and saves you debugging time and effort.

We create three desktop folders, one each for parity-client, parity-system, and eml-cts. This makes it easy to keep configuration files with the respective Parity applications, with the addition of copying the shaded/composed/uber jar files to the run folders.

We then create a command shell and cd to the respective directories.

As for all areas in build, setup, run, and drive we suggest [In Case of Difficulty](https://github.com/EnergyMashupLab/eml-cts/wiki/In-Case-of-Difficulty) which addresses common errors including those with error messages which do not clearly identify the source of the problem.

## Run and Drive

Once you have set up the three applications, each with their own desktop folder, you're ready to run the project and to drive it using collections of Postman collections with operations simulating User/Client requests to buy or sell energy.

Follow through with [Running EML-CTS - Part 2 - Run and Drive](https://www.youtube.com/watch?v=eppsg9P2vuk) shows running and driving using the standard setup.