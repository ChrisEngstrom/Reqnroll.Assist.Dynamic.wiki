SpecFlow.Assist.Dynamic uses a few conventions that helps you keep your specification readable for non-technical team members and business users but still usable when translated to code:

## Column names to properties

When translating column names to properties spaces are removed and each new word is capitalized. The first word is left alone though. So for example:  
"Birth date" translates to "BirthDate"  
"Total score" is translated to "TotalScore"  
"age" is translated to "age"  

## Property type conversions

I had an idea for converting into some common types. I'm still not sure that it's a good idea but right now properties will be converted into DateTime, double, bool and int. It does a TryParse for each and falls back to ordinary strings if nothing fits.