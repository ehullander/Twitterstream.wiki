# Welcome to the Twitterstream wiki!

***

This project analyzes random samplings of twitter tweets for their sentiment score using the AFINN-111.txt dictionary.  This tweets are then plotted on a heat map.  

* Currently, the tweepy library is used and a python fetches the tweets.  I am filtering on the USA, and so all of my tweets have location data.  
* I am calling the python script from R, and storing the JSON files to a table, and parsing using the RJSONIO library.  I merge the AFINN-111 library with each tweet and sum to score each tweet.  
* I then lookup the city and match it to a DMA code.  This is required for the Google DMA map.  
* I perform a simple statistical analysis, and plot the results.  
* Each time the script is run, a csv file is appended with the new data.  Each dump only contains a couple hundred rows, one for each DMA.     
* I am using shiny and the RStudio shinyIO server to share the app