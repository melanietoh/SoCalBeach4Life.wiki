Create new beach. **beach name must be sync'd** to the beach name when making beachmodel

```Java
FirebaseDatabase root;
                    DatabaseReference reference;
                    root = FirebaseDatabase.getInstance();

                    //creating beach
                    //Parking Lots need to be created now as they are static data
                    ArrayList<ParkingLotModel> parkingLotList = new ArrayList<>();
                    parkingLotList.add(new ParkingLotModel("lot1", "addresshere", 6.9, 10.2, 1.0));
                    parkingLotList.add(new ParkingLotModel("lot2", "addresshere", 6.9, 2.2, 2.2));

                    //Restaurants are created now as they are static data
                    ArrayList<RestaurantModel> restaurantList = new ArrayList<>();
                    restaurantList.add(new RestaurantModel("rest1", "link1", "hours", 11.1, 11.1, 100.0));

                    //Creating BeachModel
                    BeachModel testBeach = new BeachModel("beach1", 1.0, 1.0, parkingLotList, new HashMap<>(), restaurantList);
                    //sending beach to database
                    reference = root.getReference("beaches");
                    reference.child(testBeach.getName()).setValue(testBeach);
```