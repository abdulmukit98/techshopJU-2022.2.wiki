
* Create Instance


```

    FirebaseAuth firebaseAuth;
    firebaseAuth = FirebaseAuth.getInstance();
```

* On-click
```

        firebaseAuth.createUserWithEmailAndPassword(gmail, password).addOnCompleteListener(new OnCompleteListener<AuthResult>() {
            @Override
            public void onComplete(@NonNull Task<AuthResult> task) {
                caProgress.setVisibility(View.INVISIBLE);
                if (task.isSuccessful())
                {
                    Toast.makeText(CreateAccount.this, "Registered", Toast.LENGTH_SHORT).show();
                }

                else if(task.getException() instanceof FirebaseAuthUserCollisionException)
                {
                    Toast.makeText(CreateAccount.this, "Already registered", Toast.LENGTH_SHORT).show();
                }

                else
                {
                    Toast.makeText(CreateAccount.this, "Failed", Toast.LENGTH_SHORT).show();
                }
            }
        });

```
