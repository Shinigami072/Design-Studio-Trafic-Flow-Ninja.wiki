# Software Requirements Specification

## Introduction

This is a software requirements specification for the program `Traffic Flow Ninja`

This is a command line application for accessing the expected flow information for an arbitrary part of the road.

## System Features

### Traffic flow prediction

The program has to be able to create a prediction of the flow for any part of the road supported by the data gathering modules. The flow will be expressed in cars/24h, depending on road geometry and average speed in selected part of the road. 

### User Interface

* User interface will be console aplication.
* Examined part of road will be selected by road name and gps coordinates, which will be provided by user.
* Product manual as help option for client.

## System Requirements

### Python 3
* If possible, newest version of python 3.
* Pipenv version 2018.11.26

## Nonfunctional Requirements

### easy Road Geometry Module substitution

The module responsible for getting the road's geometry should be trivially replaceable 

### easy Road Mean Velocity Module substitution

The module responsible for getting the road's mean velocity should be trivially replaceable 

***

## Glossary

+ *Road Mean Velocity Module* the module responsible for resolving the specified road's current mean velocity
+ *Road Geometry Module* the module responsible for resolving the specified road's geometry
