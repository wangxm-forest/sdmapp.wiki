If you encounter circumstances that this App stops working (I got the message "Disconnected from the server..."), you can always check what goes wrong in your log. To check that, go to your shinyapp.io, then click the "Applications" tab, then find your app and click it. You will see the "Log" at the top of the page. In your log, you will see what stops your app.

* oom (out of memory).
By default, the free plan has a max memory (per app) of 1GB. ShinyApp offers different plans, and you can upgrade your plan with a max memory (per application) of 8GB, which costs 49 USD + tax monthly.

* Maximum upload size exceeded
By default, Shiny limits file uploads to 5MB per file. If you have data files bigger than that, you can go back to your app.R find the code section for the server, and add the following line above the server code section:

`options(shiny.maxRequestSize=30*1024^2)`

This increases your maximum upload size to 30MB.

* Getting a wrong map (distribution doesn't fit the coordinate data)
By default, all users will be in the same R session. If several groups are working at the same time, there is a possibility that one group will get the map made from another group's data instead.

https://shiny.posit.co/r/articles/improve/scoping/
After reading this, I think what is put in the 'server' section should run separately for each person if I am understanding it correctly. Why did people's maps get messed up?? Still no idea...