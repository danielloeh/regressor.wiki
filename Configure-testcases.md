### Configuring Testcases
Configure Testcases in sites.json as followed:


    {
      "testcase": "my_unique_testcase_name",
      "url": "http://user:password@myurl.com",
      "height": 430,
      "width": 230,
      "waitAfterDomCompleteInMs": 3000 
    }

`waitAfterDomCompleteInMs` specifies, how long the browser should wait to make the screenshot after the page sends the dom complete event.