Join Zoom Meeting
https://us04web.zoom.us/j/77463261841?pwd=hfoK9Bq2GAfHw82OU5zYiftWZSc1M7.1

Meeting ID: 774 6326 1841
Passcode: nwLZ99


==================


Pennsy Admin 

Administor -> Me 

Customer/Client -> Register

Mandatory

Create a new customer through Arrival and departures




Pennsyline Bugs

Manual adjustment on invoice price is not updating
Payments popup message about datatables - enabling Enable jQuery Migrate Helper fixed it
Processing popup over shows on gayments and mayments
 developer to add signature pending status as well 
Confirmation step is missing and payment is not created if cash to be paid is 0
Calendar view to show signature link token is missing 


Testing scenarios

Pennsyline overview
test the date range and make sure all appointment pending vs comleted paid are synced properly. The revenue and total appointment are matching . TODO : developer to add signature pending status as well 
Should be able to print and export the analytics
This section can only be viewed by pennsyline admin drivers cannot see it at all
Test the graph and other button clicks to make sure all logic works
Provide a screenshot of final overview section

Arrival & Departures Appointments
Total 5 steps
Step 1 -> Make sure all required fields are added during appt creation, first time user have to always create from this flow to make sure all the upload fields and address are gathered properly
Step 1 -> Type of appointment is populated properly, categories are pulled properly, service and drivers are showing for all categories, change the service and see if all the drivers are having access to those services, sometime some drivers will be missing for some categories if so we have to see the services settings to ensure that all drivers are assinged to that service.
Step 1 -> Make sure the date pop up is visible when user clicks it, check all the button clicks make sure no loop holes or bugs are present, any driver is set if you want system to auto assign the appointment to drivers basing on their capacity and availability
Step 2 -> Time is shown in 5 mins apart basing on the service ( each service has some duration ) so each service you pick will show different time gaps ensure the time for each service is set properly ask the client to verify the duration of each service.
Step 2 -> Make sure the calender is working properly in terms or dates etc., go back and come forward to test if any functionality is breaking
Step 3 -> Details  Steps, this is onboarding of new client where we have to take information like email phone address passport details, international phone client File PO number and any notes on that user for future references
Step 3 -> If any case if you want to update a client information you can look up the customer auto fill and should be able to create a new appointment with updated information
Step 3 -> Make sure when you load existing customer, no new customer is created and customer appointments are not overridden or removed this is crictical testing scenario dont miss it
Step 3 -> Mandatory files are all the fields provided here, espically email address name and phone address and clinet number —> we will talk to client to ensure they provide these fields
Step 3 -> If the price of service is greater than 0 we will show Booking confirmation page which is background generate an invoice in payments seciton, if the price is set to 0 no invoice is generated this needs to be understood and if clients ask we need to let them know the scenario to generate invoice after appointment is created
Step 3 -> Load user is loading all customer information we have, verify it by going to customers section and make the user profile data is loaded in all the forms, attachments you can ignore we will work in future to retreive uploads but its not mandatory as of now.
Step 3 -> Clear form clears the form and make sure when a new user information is entered the old loaded user information is not utlizied in profile creation, unique identifier is the email address if we try to create a new user with existing user email it will be update the existing customer info, verify this logic since clients can make a mistake and we don’t want them to find any issues
Step 4 -> I confirm step should be shown always if not shown the service user is added price is set to zero, this cannot happen since we have to generate an invoice and get payments later
Step 5 -> Done step. Email is trigerred to all staff and create appointments calendar should be updated with all the details, if new customer a new customer is created, a new payment entry is created in invoice section , if exisiting user information is updated. Verify other possible combinations
Status —> the appointment status is set to signature pending, the payment invoice status is set to pending, once payment is done we mark the payment as complete, the appointment status is set to signature recieved once the driver click the link in email or calendar app and take a signature from the customer, we track the status of each appointment and payment to determine which are done completely and which requires additional information.
Vefiry the appointment in calendar make sure all the information date service provider location, status of appointment as signature pending are populated correctly
there is section call created appointemnts which will have more detailed information about the appointments created verify all the information is captured the payment will show 0 of $amount once we get payment done after invoice generation this will mark as complete with $amount paid
Go to customers section and see the field total number of appointments it should be updated to +1 with this new appointment created.
…. add more test cases missing down here

Create Appointment - Calendar view
Each driver will have his appointment filtered when u click on each driver the calendars should filter make sure the calendar is sync always with new appointments created, if an appointment is not shown here it means the appointment didn’t get created so keep an eye.
More filter are avaialble use the filters and verify the filters are working
Filter All staff if we remove some drivers the UI should reflect only the driver selected in All staff dropdown, similar with locations and services.
Make sure the Month week day list view are showing properly
We control the content of calendar popup if any information needs to be added we can add it, make sure correct information is populated
Edit appointment should auto fill information, if we change the appointment service provider location and date it should reflect, make sure send notificaitons is sent only when required.
Calendar should reflect in gmail calendar app for each driver, emails are sent to all drivers we are working on fix to send to only driver, but we will mainly utilize gmail calendar app to track all drivers appointments
Calendar in gmail will show the signature link, if a driver is missing signature link email the calendar notification to admin and get the link from there.

==================




function canBeEqual(x,y)
    {
        var a = x.split("");
        var b = y.split("");
        var n = a.length;
        let A = [];
        let B = [];

        // Take only the characters which are
        // different in both the strings
        // for every pair of indices
        for (let i = 0; i < n; i++)
        {

            // If the current characters differ
            if (a[i] != b[i])
            {
                A.push(a[i]);
                B.push(b[i]);
            }
        }
        console.log(A);
        console.log(B);

        // The strings were already equal
        if (A.length == B.length &&
            B.length == 0)
            return true;

        // If the lengths of the
        // strings are two
        if (A.length == B.length &&
            B.length == 2)
        {

            // If swapping these characters
            // can make the strings equal
            for (let j = 0; j < n; j++){
                if (A[j] == A[j+1] &&
                    B[j] == B[j+1])
                    return true;
            }
        }
        return false;
    }

    canBeEqual('Nitesh','hitesN'); 




function checkTypo(A, B) {
         if(!A || !B || A.length != B.length){
            //return 'more words';
            return true
         }

         var chars = A.split('');
         for(var i = 0; i < chars.length-1; i++){
              for(var j = i+1; j < chars.length; j++){
                   var current = [].concat(chars);
                   var temp = current[i];
                   current[i] = current[j];
                   current[j] = temp;
                   var str = current.join("");
                   if(str == B){
                        return true;
                   }
               }
          }
          return false;
          if(JSON.stringify(A.split('')) == JSON.stringify(B.split(''))){
              return false; // Equal strings
           }
     }

function checkTypo(value1, value2) {

    const currentChanges = [];

    const updatedChanges = [];

    value1.split('').forEach((char, index) => {

      if (value2[index] !== char) {

        currentChanges.push(char);

        updatedChanges.push(value2[index]);

      }

    });

    console.error(currentChanges);

    console.error(updatedChanges);

    return (currentChanges.length === 1 || (currentChanges.length === 2 && currentChanges.reverse().join('') === updatedChanges.join('')));

  }

Join Zoom Meeting
https://us04web.zoom.us/j/78515980304?pwd=plkUUz_u3vpz3TTkbzFZj_Zx_rzbEv.1

Meeting ID: 785 1598 0304
Passcode: ByNv9s





https://us04web.zoom.us/j/77563528779?pwd=eEFMQndlNHBZUGdpYTFNek1CTURlUT09

http://www.jiorockers.vin/files/Telugu%20Movies/Telugu%202021%20Movies/Jathi%20Ratnalu%20(2021)%20Telugu%20HQ%20PreDVD/Jathi%20Ratnalu%20Telugu%20HQ%20PreDVD%20Single%20Part/Jathi%20Ratnalu%20(2021)%20Telugu%20HQ%20PreDVD%20Single%20Part.mp4

http://www.jiorockers.vin/files/Telugu%20Movies/Telugu%202021%20Movies/A%20-%20Ad%20Infinitum%20(2021)%20Telugu%20Original%20HDRip/A%20-%20Ad%20Infinitum%20Telugu%20Original%20HDRip%20Single%20Part/A%20-%20Ad%20Infinitum%20(2021)%20Telugu%20Original%20HDRip%20Single%20Part.mp4

https://www.mysedgwick.com/Voe/Login?ReturnUrl=%2F%3Fclientid%3DP7bNAe2X5NVMhkHUeHOESiH550Y%2A



http://www.jiorockerss.vin/files/Telugu%20Movies/Telugu%202019%20Movies/Maharshi%20(2019)%20Telugu%20Proper%20HDRip/Maharshi%20Telugu%20Proper%20HDRip%20Single%20Part/Maharshi%20(2019)%20Telugu%20Proper%20HDRip%20Single%20Part.mp4

http://www.jiorockers.run/files/Telugu%20Movies/Telugu%202019%20Movies/Falaknuma%20Das%20(2019)%20Telugu%20HDRip/Falaknuma%20Das%20Telugu%20HDRip%20Single%20Part/Falaknuma%20Das%20(2019)%20Telugu%20HDRip%20Single%20Part.mp4
1. Wanted to go over the code how flexible is it 
2. How is the packaging and deployment process can u give a brief idea how is it deployed
3. We need to deploy the changes in dev QA PreProd and production
4. How do you maintain your data of customer
5. How easy is it to migrate data from the system
6. What security are you using to protect the system

http://www.jiorockers.run/files/Telugu%20Movies/Telugu%20(2018)%20Movies/KGF%20-%20Chapter%201%20(2018)%20Telugu%20Original%20HDRip/KGF%20-%20Chapter%201%20Telugu%20Original%20HDRip%20Single%20Part/KGF%20-%20Chapter%201%20(2018)%20Telugu%20Original%20HDRip%20Single%20Part.mp4
7. Can it be integrated with Wordpress
8. What security mechanisms are set up in backend and front end
9. REQUEST TO SEND A SAMPLE CODE BASE.

Questions :




1.	Phone Ordering Flow
a.	Can we add same Take away order button beside tables button, since we get more phone orders due to covid
b.	User click on take away order button, can we have the button name or icon as T/P (Take away/Phone Order)
c.	Add new customer next to three dots so that user can add a new customer with below details
i.	Name, Phone, email, Google Auto Complete address for shipping, a new section called shipping so that we can deliver to that address(or we can add shipping info during checkout).
d.	Once user data is saved/created we can add the items to order and send it to the kitchen
e.	Once kitchen has processed the orders sends back, during checkout we need to print a label for the delivery guy which has information for shipping/delivering the food and qrcode on shipping label or reciept if customer wants to pay online using qrcode on the bill reciept 
f.	During checkout the shipping information should have different shipping methods with store pickup/flat rate for delivery, etc.,
g.	In same shipping information we need to calculate the distance of the current store address to the shipping information customer has provided(because we only deliver up to 10 miles, if under 3miles its free shipping, if more the 3 miles we do flat rate.
i.	Since we have google api intergrated we need a section which shows following details
1.	Distance of the destination from the store in miles, if its more than 10 miles we decline the order
2.	google maps which highlights the route or url for google maps
3.	Once saved we should be able to print the information on print template for the delivery driver
h.	Can you provide a sample print template with all the tags so that i can customize it accordingly

let me know if you have any questions, i have written down the flow you can let me know the pricing and what can be achieved.

Its a pleasure working with you.

Thanks.



Kitchen / Resturant Ponit of Sale(POS)

Cash Register #1 
https://pizza.justasolutionaway.com/wp-content/plugins/woocommerce-openpos/pos/dashboard
User Details 
username :hussaini.syed15/hussaini.syed15@gmail.com
Pwd: Testuser@1234
KDS(kitchen Display System)
https://pizza.justasolutionaway.com/wp-content/plugins/woocommerce-openpos/kitchen/?type=all&display=items&id=0
Billing Screen for Cash Regiser #1
https://pizza.justasolutionaway.com/wp-content/plugins/woocommerce-openpos/bill/index.php?id=5652 

Let me know if anything else is needed

=======================
Fashion Ponit of Sale(POS)

Cash Register #1 
https://ajwa.justasolutionaway.com/wp-content/plugins/woocommerce-openpos/pos/dashboard
User Details 
username :hussaini.syed15/hussaini.syed15@gmail.com
Pwd: Testuser@1234
Billing Screen for Cash Regiser #1
https://ajwa.justasolutionaway.com/wp-content/plugins/woocommerce-openpos/bill/index.php?id=2230

Let me know if anything else is needed



Mohammed Nusrat is inviting you to a scheduled Zoom meeting.

Topic: Mohammed Nusrat's Zoom Meeting
Time: Oct 13, 2021 09:30 PM Eastern Time (US and Canada)

Join Zoom Meeting
https://us04web.zoom.us/j/76705020309?pwd=ckVYOU0vR0lWNXIxM1duS0xDalVPZz09

Meeting ID: 767 0502 0309
Passcode: cricketdem


