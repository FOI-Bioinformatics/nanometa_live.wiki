# Nanometa Live 

## INTRODUCTION

Nanometa Live is a tool for performing real-time analysis of metagenomic samples sequenced with an Oxford Nanopore. The program consists of a  backend pipeline that processes the files and a frontend graphical user interface (GUI) that displays the data. The analysis can commence as soon as the Nanopore basecaller starts producing batch files, and there is no need to wait for the sequencing to finish. The GUI displays an overview of the total species composition of the sample, as well as the prescence/abundance of a set of pre-defined species (pathogens), which are determined by the user. Both the backend and the GUI updates at user-set intervals, allowing data to be displayed in real-time as it is produced by the Nanopore. 

This is a prototype of the program, meaning there are some limitations in functionality and user-friendliness, but the data displayed should be fully reliable. The program was created and tested on Ubuntu 22.04.2 LTS, but should run on any Linux distro and probably on Mac as well.

#### Backend - file processing pipeline

The backend consists of a snakemake workflow that processes the batch files produced by the Nanopore. The fastq.gz files are filtered with fastP, before classifiaction using Kraken 2. Quality control (QC) data is acquired from the Nanopore batch files in the form of the timestamp of the file, and the number of reads and base pairs in the batch. The sequences belonging to the user-defined species of interest are collected using KrakenTools, and BLASTed against reference genomes for validation.

#### Frontend - graphical user interface

The GUI is a Dash app which runs on any standard web-browser. It refreshes all displayed data on a specific time interval, using the files produced by the backend workflow. It is run separately from the backend and the live updating can be paused at any time, to allow for exploration of the graphs. When the updates are turned on again, the app refreshes with any new data that has been produced. Further explanations can be found in the section GUI below.