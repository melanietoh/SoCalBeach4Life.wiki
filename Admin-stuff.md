Create new beach. **beach name must be sync'd** to the beach name when making beachmodel

```Java
FirebaseDatabase root;
        DatabaseReference reference;
        root = FirebaseDatabase.getInstance();

//creating beach
        ArrayList<ReviewModel> testReviews = new ArrayList<>();
        testReviews.add(new ReviewModel("uid", "beach1" "eric", "displayeric", "beach sucks", 1.0));
        testReviews.add(new ReviewModel("uid", "beach1" "arella", "displayarella", "beach rocks", 5.0));

        ArrayList<ParkingLotModel> testLotList = new ArrayList<>();
        testLotList.add(new ParkingLotModel("lot1", "coordsHere", 6.9));
        testLotList.add(new ParkingLotModel("lot2", "coordsHere", 6.9));

        BeachModel testBeach = new BeachModel("beach1", "idk coords", testLotList, testReviews);
//sending beach to database
        reference = root.getReference("beaches");
        reference.child(testBeach.getName()).setValue(testBeach);


```