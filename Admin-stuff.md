Create new beach.

```Java
FirebaseDatabase root;
        DatabaseReference reference;
        root = FirebaseDatabase.getInstance();

ArrayList<ReviewModel> testReviews = new ArrayList<>();
        testReviews.add(new ReviewModel("uid", "eric", "displayeric", "beach sucks", 1.0));
        testReviews.add(new ReviewModel("uid", "arella", "displayarella", "beach rocks", 5.0));

        ArrayList<ParkingLotModel> testLotList = new ArrayList<>();
        testLotList.add(new ParkingLotModel("lot1", "coordsHere", 6.9));
        testLotList.add(new ParkingLotModel("lot2", "coordsHere", 6.9));

        BeachModel testBeach = new BeachModel("beach1", "idk coords", testLotList, testReviews);
        reference = root.getReference("beaches");
        reference.child(testBeach.getName()).setValue(testBeach);


```