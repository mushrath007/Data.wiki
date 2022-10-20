[[https://us04web.zoom.us/j/75771096835?pwd=LODbddLoiYFsoJudznp9zppg8tMkfn.1
https://us04web.zoom.us/j/76663780412?pwd=69kOjMR8I3TavyiqXKa68SmXICzzOW.1](https://us04web.zoom.us/j/71617768283?pwd=xd6s1ZLtTw7tVEERnaBSaftJqkj54L.1)](https://us04web.zoom.us/j/71617768283?pwd=xd6s1ZLtTw7tVEERnaBSaftJqkj54L.1)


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


