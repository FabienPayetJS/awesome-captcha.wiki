# Welcome to the awesome-captcha wiki!

A simple implementation of a captcha in pure js or angular using awesome font & jquery, see examples.

### It only use js and css code, and change apparence everytimes, so a robot should not read it.

## Installation

    <link rel="stylesheet" type="text/css" href="css/angular-captcha.css"/>
    <link rel="stylesheet" href="font/font-awesome-4.6.3/css/font-awesome.min.css">
    <script src="../vendor/jquery-2.1.1.min.js"></script>
    // pure JS
    <script src="../js/awesome-captcha.js"></script>
    // angular version
    <script src="../js/angular-awesome-captcha.js"></script>

## Options

    <script type="text/javascript">

    test = function(val){
    $('#result').text(val)
    }

    awesome_captcha({
    // number of icons to be shown
    iconsNumber :5,
    // interval beetween 2 refresh - optional
    interval (in sec) : 3,
    // token of the form ( an input will be create whis this token, to check on server side)
    token : '123456',
    // label 
    label : "Quel symbole est différent des autres ? ",
    // div that will contain the captcha
    container : ".awesome-captcha"}	 ,
    // callback function
    test
    );

    </script>
    

## Angular

when an item is clicked
* a $emit event is fired with the test's result
* A new hidden input is also created in the form with the test value, just check it on server side
* Submit button (set with the "cap_disable" class ) will be enabled (it has be automaticly disabled on form intialisation)

## Pure JS

when an item is clicked
* a callback is fired with the test's result
* A new hidden input is also created in the form with the test value, just check it on server side
* Submit button (set with the "cap_disable" class ) will be enabled (it has be automaticly disabled on form intialisation)

 

