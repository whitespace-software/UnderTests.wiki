# Testing Environment

https://petri.whitespace.co.uk/monday18 login: ade.undertests@wspt.co.uk password: quickCONIFER1?

```
export SVUSER=user_00u1gsxxq5RKV22op4x7
export ROOT=https://petri.whitespace.co.uk/sovapi    
export SVPWD=6A95C5CA-41C7-4AA9-B223-FB6506AA7A38

export JWT=eyJ0eX ... yM0dOw

curl -b "JWT=$JWT" $ROOT/risks | jq .
```