## Ocr-endpoint

### Purpose

This is the Restful endpoint used in combination with the ocr-core server for the Access Control System done by The DreamTeam. This project is for a Monash Industrial Experience project.

### Instructions

Setting up the spring boot Restful endpoint is quite easy and only needs a few steps.

1. Install Maven, Git, Java 9+

On Ubuntu 18:

    sudo apt install maven git default-jdk

on Ubuntu 16:

    sudo apt install maven git openjdk-9-jdk-headless

2. Build

    mvn clean install

3. Execute jar located in "target" folder

    java -jar Ocr-endpoint.jar