<h2>News - Jul 06, 2018: First development version Published!</h2>
A development “bare bones” version of the actual application was published on this GitHub repository yesterday (CONNECT WITH MOBILE ONLY !!!):<br><br><a href="https://celeribus.github.io/FasterFood">https://celeribus.github.io/FasterFood</a>
<br><br>
Yes, it does very little, but at least shows where we are headed. It reflects the latest design activities on which we have been involved (state management). What happens with the customer menu selections if the browser refreshes or if the mobile phone becomes briefly disconnected? We have managed to preserve customer selections in those cases. At least to some extent, the customer may even make selections while offline and the server becomes updated with session storage data when the connection is recovered.
<br>
<h2>News - Jun 25, 2018</h2>
We have spent some time organizing the routing configuration in order to have the application dashboard and the corresponding features accessible from any of the views by just clicking the upper right button and overlaying it just partially over the view that the customer was using. Please play the included mobile video using the link below to have an idea. Remember that since this is a mobile web app, it works well on either Android or iPhone.
<br><br>
<a href="https://youtu.be/Pyna7D9ML04">Faster Food video sample</a>

<h2>News - May 29, 2018</h2>
This project is making progress in the coding side. Priority is being given to the general layout of the ordering window. Below is an actual screenshot of an iPhone 8 making access to the Angular application that is being served from a laptop.
<br><br></br>
<img src="https://github.com/Celeribus/FasterFood/blob/master/docs/img/LayoutImg01.png">
<p>Data is temporarily being provided as a list of hardcoded values by Angular. This will later be replaced by the database data source. The images and pricing data are to be provided and under the control of each restaurant owner or manager. Buttons to add or remove items from the customer order were already added.</p>

<h2>News - Jul 06, 2018: First development version Published!</h2>
A development “bare bones” version of the actual application was published on GitHub yesterday (CONNECT WITH MOBILE ONLY !!!): <a href="https://celeribus.github.io/FasterFood">https://celeribus.github.io/FasterFood</a>

Yes, it does very little, but at least shows where we are headed. It reflects the latest design activities on which we have been involved (state management). What happens with the customer menu selections if the browser refreshes or if the mobile phone becomes briefly disconnected? We have managed to preserve customer selections in those cases. At least to some extent, the customer may even make selections while offline and the server becomes updated with session storage data when the connection is recovered.

<h2>News - Sep 30, 2018: Order Data Structure Refined</h2>

Significant changes have taken place in the data structure that holds the order to be submitted by the customers in order to allow any given menu item to be added multiple times by just clicking the [Add] button as many times as needed. No need to go into the detail view unless special options are to be selected for the duplicate items (multiple units of the same item). The detail view is accessed by clicking on the item image. For menu items that provide options, multiple instances will appear in the detail view. This behavior is still being refined.

