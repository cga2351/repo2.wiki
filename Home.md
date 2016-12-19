### Welcome to the repo2 wiki!
### this is a test page of the mark down syntax!

###code
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Example of a call to a native method
        TextView tv = (TextView) findViewById(R.id.sample_text);
        tv.setText(stringFromJNI());
    }


###code
    this code

I `strongly` recommend against using any `<blink>` tags.
![alt text](file:///C:/Users/cga2351/Desktop/1.jpg "Title")

I get 10 times more traffic from [Google][google link] than from
[Yahoo][yahoo link] or [MSN][msn link].

[google link]: http://google.com/ "Google"
[yahoo link]: http://search.yahoo.com/ "Yahoo Search"
[msn link]: http://search.msn.com/ "MSN Search"

this is an [example link](http://baidu.com "with a title").

* A list item.With multiple paragraphs.
* Another item in the list.

1. aaa
2. bbb
3. ccc

> 1.aaa
>> 2.bbb
>>> 3.ccc

* aaa
* bbb
* ccc

this is ***emphasized text***

this is ___emphasized text___

first title 
=
second title
-

>#aa
>>##bb
>>>###cc
>>>>####dd
>>>>>#####ee

#title1
##title2
###title3
