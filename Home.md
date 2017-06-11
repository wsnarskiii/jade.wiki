---
title: "JADE"
author: "WS"
date: "11 czerwca 2017"
output: html_document
---

```{r setup, include=FALSE,warning=FALSE,message=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

```{r,echo=FALSE,warning=FALSE,message=FALSE}
setwd("C:/Users/Administrator/Desktop")
library(dygraphs)
library(xts)
dane<-read.csv("JADE.csv", sep=";", dec=",", header=TRUE)
dane[is.na(dane)] <- 0
dane$czas<-as.POSIXct(dane$czas,format="%H:%M:%S")
dane.xts <- xts(dane[,], order.by=dane$czas)
```


```{r echo=FALSE}
dygraph(dane.xts,ylab="Slots",xlab="Time", main="Kształtowanie się składów na poszczególnych stanowiskach") %>% dyRangeSelector(height=50)
```


