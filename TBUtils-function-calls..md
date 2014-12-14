TBUtils is one of the core blocks on which toolbox is build. It contains most of functions used to interact with reddit. This page will attempt to explain what each function calls does and how it can be used. 


### Public variables

The public variables defined are mostly used to determine certain states like what page you are on, what version of toolbox this is or if a certain mode is on. The variable names are pretty self explanatory. 



### Time functions. 

###### TBUtils.minutesToMilliseconds

Feed this thing a javascript epoch and it will return minutes. 

###### TBUtils.timeConverterISO 

Feed this thing an UNIX timestamp (reddit provides those in the api) and it will return the time and date in ISO format. 

##### TBUtils.timeConverterRead

Feed this thing a UNIX timestamp and it will return a human readable (assuming you use commie EURO time) time. 


### Misc 

###### TBUtils.title_to_url

This handy little function will make a text suitable for usage in urls. It is used to construct urls like you see them on reddit. 

###### TBUtils.template

Handy little template function. Example:  

        TBUtils.template('/r/{{subreddit}}/comments/{{link_id}}/{{title}}/', {
                    'subreddit': 'toolbox',
                    'title':  title_to_url('this is a title we pulled from a post),
                    'link_id': '2kwx2o'
                });



