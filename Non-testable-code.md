Best way to write good unit tests are to ensure that our code is testable.

**Unit testing forces you to actually use the class you are creating and punishes you if the class is too big, contains more than one responsibility and/or designed poorly.**

Let's take an example.
In a review collection framework, first an e-mail is sent out to customers who made a booking with us. This e-mail can be used to direct them to the review collection form. 
Suppose I want to validate the hotelBooking. For this, I will create a hotelBooking. I have the identifiers with me, like userID, bookingID, check-in and check-out date/time, hotelID etc and a HotelBookingCreator API as well. 
`

public class HotelBookingCreator {
    ....
    
    public HotelBooking createHotelBooking(TriggerData triggerData) throws ParseException {
        Date curatedCheckoutDate;
        HotelData hotelData = (HotelData) triggerData.getData();
       ...
        
        HotelBooking hotelBooking = new HotelBooking(
                hotelData.hotelId,
                triggerData.getTrip().itinId,
                triggerData.getTrip().tripId,
                triggerData.getTrip().orderNumber,
                triggerData.getTrip().itineraryNumber,
                triggerData.getContactLocale().langId,
                ....
`

Can you see a problem with this API?

To create a hotelBooking, I need to have another POJO called TriggerData. So, the usage becomes:

`

        TriggerData triggerData = createSampleTrigger(TriggerType.HUR, triggerId, itin, tpid, eapid,
                tuid, hotelId, langId);

        HotelBooking booking = hotelBookingCreator.createHotelBooking(triggerData);
`

Such tightly coupled code can make it impossible to write unit tests for hotelBookings without creating TriggerData POJO..making it a clear warning sign that something needs to be changed here