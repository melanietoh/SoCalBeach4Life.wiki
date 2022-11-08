Create new beach. **beach name must be sync'd** to the beach name when making beachmodel

```Java
FirebaseDatabase root;
                    DatabaseReference reference;
                    root = FirebaseDatabase.getInstance();

//creating beach
//REVIEW ARRAYLIST SHOULD BE EMPTY. REVIEWS SHOULD ONLY BE CREATED WITH DATABASEHELPER
                    ArrayList<ReviewModel> testReviews = new ArrayList<>();

                    ArrayList<ParkingLotModel> testLotList = new ArrayList<>();
                    testLotList.add(new ParkingLotModel("lot1", "addresshere", 6.9, 10.2, 1.0));
                    testLotList.add(new ParkingLotModel("lot2", "addresshere", 6.9, 2.2, 2.2));

                    BeachModel testBeach = new BeachModel("beach1", "idk coords", testLotList, testReviews);
//sending beach to database
                    reference = root.getReference("beaches");
                    reference.child(testBeach.getName()).setValue(testBeach);


```