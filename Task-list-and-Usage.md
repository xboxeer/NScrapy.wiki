# # Welcome to the NScrapy wiki!
NScrapy is a .net Spider Framework which provide an easy way to write your own Spider
The idea of NScrapy comes from the famous python spider Scrapy, NScrapy is currently working on the below items
* 1. 1.Logs all the inforamtion while Crawling the website
     
     This is partially done
* 1. 2.Handle Exceptions while async download page throws excetpion
     
     This is done
* 1. 3.Item Pipe line function so that we can easily store the inforamtion crawled by your spider
     
     Item Loader alrady have a very simple implementation
* 1. 4.Add MessageQueue middleware to support distributed spider
     
     This is done, but not as a middleware approach, rewrite the scheduler and added RedisScheduler to conduct the connection between Downloader and Spider
* 1. 5.Ajax Crawl support
* 1. 6.Other items TBD
