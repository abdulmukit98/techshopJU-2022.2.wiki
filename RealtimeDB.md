Data  entry

```

    DatabaseReference databaseReference; 
    databaseReference = FirebaseDatabase.getInstance().getReference("student");

        String key = databaseReference.push().getKey();
        Student student = new Student(name, age);
        databaseReference.child(key).setValue(student);
        
```
