1.raw--will stop from printing /t as actual tab

print(r'/ttest')

2.Literal pattern
texttosearch='aabcsdfdsfsdfd'
import re
pattern = re.compile(r'abc')
matches  = pattern.finditer()
for match in matches:
    print match

o/p:_sre.SRE_Match object;span(1,4),match='abc')

so this can used using indexes like 

print(texttosearch[1:4])

3.



