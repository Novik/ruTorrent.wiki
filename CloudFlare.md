# Plugin CloudFlare

## Description

This plugin allows to scrape the DDOS protection from Cloudflare.
It requires python and the module cfscrape. The plugin is loaded only if python is present and can import the module cfscrape.

It has been tested successfully with python3.

Technically the module will pass the challenge of the cloudflare protection and output 2 cookies. The cookies are added to the session to reach the page correctly.
The plugin is used on extsearch/yggtorrent 
