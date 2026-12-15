# FAA-Laser-incidents

An analysis of reports of lasers being shone at aircraft in the United States, based on the Federal Aviation Administration's (FAA) laser incident reports. The project:

queries a laser incident data warehouse on Amazon Redshift
extends it with the FAA's 2021 report through an ETL (extract, transform, load) pipeline
uses pandas and Altair to answer questions about where incidents happen, how often people are injured, how incidents changed over time, which aircraft are affected and at what altitudes
