# SoVAPI Endpoints
Each of these endpoints needs $ROOT = https://petri.whitespace.co.uk/sovapi on the beginning. For instance https://petri.whitespace.co.uk/sovapi/version

Most endpoints need a JWT token cookie, which I pass as -b "JWT=$JWT"

Many expect JSON payloads, so need -H "Content-type:application/json"

I use $SV for the unique reference of a risk, e.g. SVuser_00u1gsxxq5RKV22op4x7::1606291492331

## /version/
Version message

## /risk/
List of risks

## /risk/$SV
Full detail of a risk

