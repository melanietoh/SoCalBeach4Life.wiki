Welcome to the SoCalBeach4Life wiki!

## Beach Access.  

Get list of beaches. Work must be done inside function

```
FirebaseDatabase root = FirebaseDatabase.getInstance();
        root.getReference("beaches").get().addOnCompleteListener(new OnCompleteListener<DataSnapshot>() {
            @Override
            public void onComplete(@NonNull Task<DataSnapshot> task) {
                if (!task.isSuccessful()) {
                    Log.e("firebase", "Error getting data", task.getException());
                }
                else {
                    GenericTypeIndicator<HashMap<String, BeachModel>> t = new GenericTypeIndicator<HashMap<String,BeachModel>>() {};

                    List<BeachModel> yourStringArray = new ArrayList<>(task.getResult().getValue(t).values());
                    Log.d("firebase", String.valueOf(yourStringArray));
                }
            }
        });
```
