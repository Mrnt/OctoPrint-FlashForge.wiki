You can configure Cura to send your sliced print file directly to the printer but first you will need to configure a connection from the printer profile in Cura to the instance of OctoPrint/OctoPi that is controlling the printer.

In Cura, go to Settings > Printer > Manage Printers...:
![](./images/SelectPrinter.png)
* Select your printer from the list
* Click **Activate**
* Click **Connect to OctoPrint**

In the dialog that appears click **Add** to get another dialog where you can manually configure an OctoPrint connection:
* Enter an **Instance Name** that describes the new connection
* Enter a the OctoPrint/OctoPi hostname (eg octopi.local) or its IP address in the **IP Address or Hostname** field
* Enter the **Port Number** (by default OctoPrint/OctoPi uses 80 but if you are running it on your desktop it may be using port 5000)
* Enter the **Path** (by default it will be a single **/**)
* Click **Ok**
