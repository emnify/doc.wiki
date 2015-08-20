# SMPP Integration Guide

EMnify customers can exchange SMS with their endpoints through 2 different interfaces: our RestAPI and/or through a SMPP bind towards the EMnify SMSC. If you are looking for the RestAPI please go here https://cdn.emnify.net/api/doc/EMnify-API-collapsible.html

If you want to integrate via SMPP your system will need to implement an ESME (client) and EMnify SMSC will act as server.

We only support SMPP Version 3.4, you can find the original specification here http://opensmpp.org/specs/SMPP_v3_4_Issue1_2.pdf

## Access to SMPP Server

Please configure your ESME to connect to

**smpp.emnify.net:2775**

Our SMPP Server is listening on TCP-Port 2775 for your incoming connections form your system. 

## MT SMS Flow

## MO SMS Flow

## Supported SMPP commands
