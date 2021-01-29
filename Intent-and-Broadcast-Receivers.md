**# Sending and Retrieving Data Using Broadcast Receivers:**
************************************************************

1. **On Create Method Register Broadcast Receiver at where We have to Get Data**
 ### try {
###             registerReceiver(broadcast_receiver, new IntentFilter("list_image_click_broadcast"));
###         } catch (Exception e) {
###         }

2.  #  **Receiving image here By Selecting image from Recyclerview **
   ###  BroadcastReceiver broadcast_receiver = new BroadcastReceiver() {
###         @Override
###         public void onReceive(Context arg0, Intent intent) {
###             String action = intent.getAction();
###             if (action.equals("list_image_click_broadcast")) {
###                 int index = intent.getExtras().getInt("index");
###                 ImageModel_IncidentDetail model = incidentDetailArrayList.get(index);// Here we have List of Images added Using Model class and RV
###                 selected_image_details_update.setImageResource(model.getImage()); // Assigning The above images here.
###             }
###         }
###     };

3.  # **Override Destroy Method in Same Activity **
   ###  @Override
###     protected void onDestroy() {
###         super.onDestroy();
###         try {
###             unregisterReceiver(broadcast_receiver);
###         } catch (Exception e) {
###             // already registered
###         }

###     }

4.   ### Sending Images From Image Adapter Using intent and Broadcast Receivers On click of Recyclerview Images 

###  Intent intent = new Intent("list_image_click_broadcast");
###                 intent.putExtra("index", position);
###                 context.sendBroadcast(intent);
