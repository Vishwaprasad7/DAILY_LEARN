
#                                      keywords
1.keywords

these are the universal standards words which are predefined by developers to preform some specific task

there are total 35 key  words in python

out off 35 key words we have 3 special keywords
those are true false and none
why they are specials
1. we can assign them as value to a variable
2. these keywords starts from uppercase characters

syntax
 import keyword
keyword.kwlist


#                                     variables
2.variables

it is container which is used to store the address of the value

syntax
 variable = value
 
#                                memory allocation

```text
  variable space     value space
       a              0x11
        0x11          55
```

-id function
 it will return the address of a value
syntax
 id(var/value)
it  save the value first then its save the variable
 we can identify the value by using variable

when u store a value in same variable it overwrite old address with new address means the same  variable show the new value with difference address
 
when u save the same value in different variables its show the same addressor its save that both value at same address

 
#                           MVC = multiple variables creation


it is a process of creating multiple variables in single instruction /line

syntax

var1,var2...var_n=val1,val2___ val_n

```text
variable-space            valuespace
a                           0x11
0x11                          15
b                           0x12
0x12                          30
c                         0x13
0x13                       45
```

2.ex m,n,m=22,33,44

```text
variable-space            valuespace
m                          0x11
0x11                          22
b                           0x12
0x12                          33
                            44
```
its overwrite the old address with new one

m,n,q=10,20,10
```text
  variable-space            valuespace
m                          0x11
0x11                          10
n                          0x12
 
0x12                       20
q
0x11
```


for mvc the number of variables must be equal of values
ex a,b,c=1,2,3 (this ok)
 a,b,c,d=1,2,3 (this is not ok)this show error
a,b,c=1,2,3,4(this is not ok) this show error



#                                              identifiers
 
it is the name given to the variable, function, class, object, method.......
 there isa 5 rule of identifiers

rule no.1 it should not be keyword
keywords has some specific task that's why we cant use as identifiers

rule no 2  identifier should not start with a number
ex 2a =10
a=10/2
a=5
it will create a confusion

rule no.3
 it should not contain any wide space
it should not contain any wide space in between and at the start

rule no.4
it should not contain any special character except underscore(_)

rule no.5
 we can pass n numbers of characters in identifiers but as per industrial standards we should not accessed 79 characters


#                                           data types

it is going to specify the type of the data
 

datatypes

1 single-value dt / individual dt
.integer
.float
. complex
. Boolean

2  multi-value dt/ collection dt
.string
.list
.tuple
.set
.dictionary

 
#                                            single-value dt


#                                                       integer
 
it is real numbers without decimal point

syntax
 var=value
ex a=79
output
79
type function
type(type/var)
it will return the type of the data type
ex type(b)
ot<class'int>

.default value
 it is an initial value and they are internally equal to false

.Non-default value -
non default is alwas ture

the values except default values they are internally equal to true


bool function
syntax:
bool(var/value)

it is used to check whether the value is default or not
if value is default it will written false
if value is not default it will written true


#                                                   float


 it is a real number with decimal point.

 syntax
var=value
f=6.9
-
-
```text
|variable_space |        value_space  |
|_______________|_____________________|           
|   f           |              0x1    |
| 0x11          |             6.9     |
```

default values is 0.0
h=0.0
bool(h)
o/t false
bool(h)
ot false


#                                               complex 
  
syntax
 it is a combination of real and imaginary value
ex
var = a+bj
 a real part  b is real part j is the imaginary part
ex
c=2+4j
type(C)
class 'complex'
```text
variable_space              value_space
 c                            0x1
0x11                           2+4j
```
it will not except any other character as imaginary term except j
 
default value oj
 

#                                            Boolean


it consist of only two values
true and false

it is act an resultant  for the question
ex
7>3
ot true
8>88
ot false
ex t=true
ot true
f= false
ot false


```text
|variable_space      |       value_space
|    t               |             0x12
|   0x12             |            true
```


#                                                    multivalued  datatype /collection

mvdt
in this it is going to store multiple values in single variables in from of collection

#                                                         String

 it is collection of characters in close between  ' '," ", ''' ''' .

syntax:(str)
some times we use word which contain apostrophe  that's why 
var = 'value1 value2.....val_n' single quote f='happy father's day' when we are writing this kind of things so it will create confusion so avoid this there is option of double coat
 
var = "value1 value2.....val_n" double quote


var = '''value1 value2.....val_n''' triple coat = by using triple coat we can directly go to the next line without closing a  triple quote
d='''Hello this is python class
today is Saturday
our class timing is 8.30'''
 
it is the collection of directors in closed between either ' ' ," ",'" '"

characters can be alphabets numbers special characters as well as alpha numeric values
ex s='hello'
```text
variable_space              value_space
 s                           0x12
0x12                        |h |e |l |l |o|
```
ex
f="happy father's day"

```text
variable_space              value_space
 f                           0x12
0x12                        |h |a |p |p |y |  |f |t | h| e |r | '| s|  | d | a | y|
```

default value of string is empty qouets value
ex
st=''

in built functions of string
1.len()
2.isupper()
3.islower()
4.isdigit()
5.isalpha()
6.lower()
7.upper()
8.split()
9.replace()
10.swapcase()
11.capitalize()
12.title()
13.ord()
14.chr()
15.count()

1 len()

 it will return the length of the collection
 syntax
            len(var/value)
 ex st="hello"
len(st)
ot=5

2.isupper()
         it will return true if the given value is in uppercase

syntax : var.isupper()
'B'.isupper()
out true
 a='B'
a.isupper
true




3.islower()

it will return true if given value is in lowercase else false
'b'.islower()
out true
 a='b'
a.islower
true





4.isdigit ()

it will return  true if the given value is digit
syntax var.isdigit()
ex
s='7'
s.isdigit()
ot true
'7'.isdigit
ot true


5.isalpha()

it will return  true if a string contains only alphabetic characters (A–Z or a–z).
 syntax
syntax var.isalpha()

a='vishuuu'
a.isalpha()
True
a='vishuuu7'
a.isalpha()
False



6.lower()

  it is used to convert all the alphabets present in string/ collection into lower case
 syntax  var.lower()

ex
st= 'heLLO'
ot hello


7.upper()

it is used to convert all the alphabets present in string/collection into upper case

syntax
var.upper
ex
s='upper'
s.upper()
ot UPPER




8.split()

it is splits the string based on wide space and store it into list.


syntax var.split()

ex
v='Hi i am vishwaprasad'	
v.split()
['Hi', 'i', 'am', 'vishwaprasad']
ex.
h='Hello everyone how are you'
h.split('o')
['Hell', ' every', 'ne h', 'w are y', 'u']



9.replace()

 it is used to replace the any specific old character into new character

syntax:
        var.replace('old_char',new_char)
ex h='Hello everyone how are you'
h.split('o')
['Hell', ' every', 'ne h', 'w are y', 'u']
h='Hello everyone how are you'
h.replace('e','a')
'Hallo avaryona how ara you'
h.replace('e','*')
'H*llo *v*ryon* how ar* you'
h.replace('you','no')
'Hello everyone how are no'
 


10.swapcase()

syntax
var.swapcase()
 it will used to convert upper case character into lower case and lower case character into upper case

ex st='Hi EvEroYon'
st.swapcase()
'hI eVeROyON'




11.capitalize ()

it will convert only first letter of string into upper case
syntax var.capitalize()
ex v='bro how are u'
v.capitalize()
'Bro how are u'



12.title()

it will convert first character of each word in string in to upper case
syntax var.title()
 v='bro how are u'
v.title()
'Bro How Are U'
 


13.ord()

 it is used to get the ascii  value of any character(ASCII stands for American Standard Code of Information Interchange.)

A-Z=65 TO 90
a-z=97 to 122
0-9=48 to 57
syntax ord('chr')
ord('z')
122
ord('0')
48
ord('@')
64
ord('*')
42
ord('~')
126



14.chr()

 it is used to get character for present  particular ASCII value.
syntax
chr(ASCII Value)
ex
  chr(33)
'!'
chr(77)
'M'
chr(99)
'c'
chr(55)
'7'



15.count()

it will return the count of the occurrence of any specific character present in the string
syntax var.count('char')

st='hi everyone'
st.count('e')
3

#                                               indexing 

it is used to access the particular value from the collection
it a process of accessing any particular/specific value from the collection 

syntax: var[index]
s='hello everyone'
s='hello everyone'
s
'hello everyone'
s[-2]
'n'
s[9]
'r'


s            0X11
          0 1  2  3 4 5 6 7 8 9 10 11 12 13
0X11      h|e |l |l|o| |e|v|e|r|y |o| n| e|
        -14 -13........
ex2
 st='python is easy to learn'
st='python is easy to learn'
st[10]
'e'
st[-5]
'l'

#                                                 slicing

:- it is use to access multiple values/group of values from the collection
 it is process of extracting the group of characters from a string 
default of ending is last value of collection
default value of strating is 0
default value of updaation is 1

syntax:-
var[starting value:ending value -/+1 :updation val]
t="thursday you'll have holiday"
s[0:9:1]
'hello eve'
t[0:9:1]
'thursday '
t[0:9:2]
'tusa '
s='h e l l o e v e r y o n e'
s[0:9:2]
'hello'

updation how it works if give updatetaipn and start the slicing from 0 and it end to 9 and updaton is 2 it work like 0+2=2'2=2=4,4+2=6,6+2=8


access the characters in even index 
 access the characters in odd index 
n="python is easy "
n[::2]
'pto ses '
n[1::2]
'yhni ay'
  

n
'python is easy '
s
'hello everyone'
t
"thursday you'll have holiday"
s[-10:-15:-1]
'olleh'
n=[-1:-5:-1]
SyntaxError: invalid syntax
n[-1:-5:-1]
' ysa'
n[-1:-6:-1]
' ysae'
n[-6:-8:-1]
' s'
n[-7:-9:-1]
'si'
n[-10::-1]
'nohtyp'
t
"thursday you'll have holiday"
t[-1:-8:-1]
'yadiloh'
t[-9:-14:-1]
'evah '
[-14:-21:-1]
SyntaxError: invalid syntax
t[-14:-21:-1]
"ll'uoy "
[-21::-1]
SyntaxError: invalid syntax
t[-21::-1]
'yadsruht'





 
#                                                       LIST

it is collection of homogenous and heterogenous elements enclosed between square  briquets[]
 
all data in briquets is same type like[5,7,8,9] all data it is integer so it is homogenous 

all data in briquets is different  type like[5,a,b,9] some data is in integer from and some is string  so it is heterogenous
 
syntax

var =[val1,val2,val3..] 


and empty briquets are default value of list
a=['a','b']
type(a)
<class 'list'>

c=['a',7,9,0,'fs']
c
['a', 77, 9, 0, 'fs']
type(c)
<class 'list'>


variable                   value

c                           0x55 
0x55                     | a |77| 9| 0| fs|

ex

l=[33,True,"hello",22.33]
l[2]
'hello'
ex
l[1:3:1]
[True, 'hello']





modification w.r.t indexing
 syntax 
 var [indexing_num]=new_value
  
ex
l
[33, True, 'hello', 'no one']
l[2]=99
l
[33, True, 99, 'no one']

ex

l
[33, True, 'hello', 22.33]
l[3]="no one"
l
[33, True, 'hello', 'no one']

c=['a',7,9,0,'fs']
c
['a', 77, 9, 0, 'fs']
variable                   value

c                           0x55 
0x55                     | a |77| 9| 0x11| fs|

                                  0x11
                                |h|e|l|l|o|

ex
  

l=[33, True, 'hello', 22.33]
l
[33, True, 'hello', 22.33]
l[2]
'hello'
l[2][4]
'o'
 
ex

l=['hello',True,22,[55,66,77]]
l
['hello', True, 22, [55, 66, 77]]
l[-1][-2]
66


# NOte: collection inside the another collection is known as nested colletion

ex

l=['hello',True,22,[55,66,77]]
l


 l[-1]
[55, 66, 77]
l[-1][-1]
77
l[-1][-1]=88
l
['hello', True, 22, [55, 66, 88]]

list is mutable data type 

l
['hello', True, 22, [55, 66, 88]]
l[0]
'hello'
l[0][1]='a'
Traceback (most recent call last):
  File "<pyshell#67>", line 1, in <module>
    l[0][1]='a'
TypeError: 'str' object does not support item assignment



# in built functions of list 

1.append() 
2.pop(): 2.1 var.pop(index)
 3.insert()
 4.remove()
 5.extend()
 :6.sort()
 7.reverse
1.append()

it is used to add the new element in the last of the list .
var.append(val)
 
ex

l
['hello', True, 22, [55, 66, 88]]
l.append(77)
l
['hello', True, 22, [55, 66, 88], 77]


2.pop()
var.pop()
 it is used remove last element from the list
ex 

l
['hello', True, 22, [55, 66, 88], 77]
l.pop()
77

l
['hello', True, 22, [55, 66, 88]]


2.1 var.pop(index) 

#it will remove the element present at the index from list
 

l
[33, True, 'hello', 22.33]
l.pop(2)
'hello'
l
[33, True, 22.33]



3.insert()
it will add the new element at specified index

in my words --it will add the element present at the index which we specifi  from list
var.insert(index,value)

l=[33, True, 'hello', 22.33]
l
[33, True, 'hello', 22.33]
l.insert(2,99)
l
[33, True, 99, 'hello', 22.33]



 


4.remove()
var.remove(value)
it will remove the mentioned value from list

l=[33, True, 'hello', 22.33]
l.remove(True)

l
[33, 99, 'hello', 22.33]


5.extend():
it will add the new list into existing list.
var.extend(new_list)

ex 


a=[12,3,4,4,5]
b=[True,'hi',33]
a.extend(b)
a
[12, 3, 4, 4, 5, True, 'hi', 33]
b
[True, 'hi', 33]

b
[True, 'hi', 33]
b.extend([1,3,'jay'])
b
[True, 'hi', 33, 1, 3, 'jay']


6.sort()
it will sort list in ascending order
var.sort()
if your list is heterogenous sort will not work


k=[11,22,782,4,1334,22,4,22]
k
[11, 22, 782, 4, 1334, 22, 4, 22]
k.sort()
k
[4, 4, 11, 22, 22, 22, 782, 1334]

descending
 k.sort(reverse=True)
k
[1334, 782, 22, 22, 22, 11, 4, 4]
 

7.reverse
it reverse the list  

l
['hello', 'hi', 'nice', 'zebra']
l.reverse ()
l
['zebra', 'nice', 'hi', 'hello']




#                                                    tuple
 

it is a collection of homogenous ND HETROGENOUS elements enclosed between parenthesis 

 syntax 
  var=(val1,val2,val2....vla3) 


t=("hi",33,True,"bye",9.6)
t
('hi', 33, True, 'bye', 9.6)
type(t)
<class 'tuple'>
default value is () empty parenthesis 
n = ()
type(n)
<class 'tuple'>

a tuple is a immutable data type we can not the change the value

in built functions of tuple 

1 count
2 index
 
                                                                          
#                                             set
 it collection of  homogenous ND HETROGENOUS elements enclosed between curly braces {}

set is mutable data type 

set will not except any mutable data as an element   

var={val1,val2,val3.....val_n}
indexing not allowed  //// it will not support indexing and slicing 
it does not allow duplicates values 
m={33,77,88,33}
m
{88, 33, 77}
unordered means it will change the values and show in unordered from 
 Set is a unordered data type  
n={"a",33,"no",99,"jj","mm",77}
n
{33, 99, 'no', 'mm', 'jj', 'a', 77}

s={11,True,0,1,"hi"}
s
{0, True, 'hi', 11}
 because 0 is internally false and true is 1
and it also follows first come first serve 

s1={"@",1,4-2j,True}
s1
{1, '@', (4-2j)}

 default value

s=set()
type(s)
<class 'set'>
bool(s)
True

in built function of set
1 add 
2 pop()
3 remove()
4 union ()
5 difference ()
6. intersection()



1 add 
  syntax var.add(value)
 it add the  new element in set at random position 
s1={"@",1,4-2j,True}

s1.add("hello")
s1
{1, '@', 'hello', (4-2j)}
s1.add(99)
s1
{1, 99, 'hello', '@', (4-2j)}

2 pop()
 syntax 
   var.pop()
it will reomove the first elemeant from the set

s1={1, 99, 'hello', '@', (4-2j)}
s1.pop()
1
s1
{99, 'hello', '@', (4-2j)}


3 remove()
 syntax 
 var.remove(value)
remove a specific value which we give 
s1
{99, 'hello', '@', (4-2j)}
s1.remove(4-2j)
s1
{99, 'hello', '@'} 

4 union ()
   syntax
 it will combine or merge both the  sets without  duplicate 
         var_1.union(var_2)
s={22,44,66,True,"hi"}

s1={"bye",66,True,22}

s.union(s1)
{True, 66, 'bye', 'hi', 44, 22}


5 difference ()
syntax
  var_1.difference(var_2)
it will return unique elements from the set1
s1
{'bye', True, 66, 22}
s
{True, 66, 22, 'hi', 44}
s.difference(s1)
{'hi', 44}

6. intersection()
 syntax    
  var_1intersection(var_2)
it will return only comman  elements from both the sets 

#                                                dictionary

 
 
it is collection of key and value pair enclosed between curly braces {}  

var={k1:v1,k2:v2,.....kn:vn} 

NOTE :- 1st key should be the immutable value and value can be of any data type 

-key must be unique 
d={True: 11, 'phone': 'no', 5.3:False,(2,3):[2,3]}
d
{True: 11, 'phone': 'no', 5.3: False, (2, 3): [2, 3]}

variable                   value

d                           0x55 
0x55                     TRUE | 11
                         0X11 | 0X22
                         5.3  | FALSE
                         2.3  |2.3


TO add new key value pair into dictionary

syntax:
       var[new_key]=new_value

d
{'a': 44, 'phone': 'no', 5.3: False}
d['z']='abcd'
d
{'a': 44, 'phone': 'no', 5.3: False, 'z': 'abcd'}

TO modify the existing key value pair .

var[new_key]=new_value

d
{'a': 44, 'phone': 'no', 5.3: False, 'z': 'abcd'}
d['z']='jay ho'
d
{'a': 44, 'phone': 'no', 5.3: False, 'z': 'jay ho'}

IT DOES NOT SUPOORT INDEXING AND SLICEING 

TO ACCESS THE VALUE 

SYNTAX:
        VAR[KEY
d={'a': 44, 'phone': 'no', 5.3: False, 'z': 'jay ho'}

d['phone']
'no']
 DICTIONARY IS MUTABLE DATA DTYPE 

default value empty {}

# in built functions of dictionary 
1.var.keys()
2 var.values()
3 var.items   
4 var.get(key)
5 var.pop(key)                                                                               
6 d.pop('a')                                                                         
7 var.popitem()
8 var.clear()
9 d.clear() 

1.var.keys()

 d.keys()
dict_keys(['a', 'phone', 5.3, 'z'])

it will return the key layer of the dictionary  
start first

 2 var.values()
d.values()
dict_values([44, 'no', False, 'jay ho'])
 it wll return the value layer of the dictionary

3 var.items 
d.items()
dict_items([('a', 44), ('phone', 'no'), (5.3, False), ('z', 'jay ho')])

it will return all the key value pair in the from of tuple 

4 var.get(key)
d.get('z')                                                                   
'jay ho'
                                                                              
     
                                                                    
it will return the value of the key 

5 var.pop(key)
d
{'a': 44, 'phone': 'no', 5.3: False, 'z': 'jay ho'}

6 d.pop('a')
44
d
{'phone': 'no', 5.3: False, 'z': 'jay ho'}
 it is used to remove specify key value pair 

7 var.popitem()

d={'a': 44, 'phone': 'no', 5.3: False, 'z': 'jay ho'}
d.popitem()
('z', 'jay ho')

it is used to remove last key value pair from dictionary

8 var.clear()
 it will remove whole key value pairs from dictionary  
 
9 d.clear()
d
{}



#                                                     Typecasting



Typecasting:-  it is process of changing the type of the data from one type to another.

syntax:- destination_type(source_type)

n=77
type(n)
<class 'int'>
float(n)
77.0
type(n)
<class 'int'>
str(n)
'77'

complex(n)
(77+0j)
bool(n)
True

list(n)
Traceback (most recent call last):
  File "<pyshell#8>", line 1, in <module>
    list(n)
TypeError: 'int' object is not iterabled

we cannot change type of single value data type  into collection  data type  

v=(77,'vishu',99,88)
list(v)
[77, 'vishu', 99, 88]
tuple(v)
(77, 'vishu', 99, 88)

set(v)
{88, 99, 77, 'vishu'}

# integer to other data type                                                             

source_type              destination_type


   int                    float(.0 added)
                          complex(+0j added)
                          bool
                          str(pushed the data into single quote )     
                            
                          list
                          tuple -directly we cannot typecat the svot
                          set     into collection
                          dict 





# float to other data type

source_type              destination_type


   float                  int(.0 removed )
                          complex(+0j added)
                          bool
                          str(pushed the data into single quote )
 
                          list
                          tuple -directly we cannot typecat the svot
                          set     into collection
                          dict:- IT store value in key and value pair


# bool to other data type

source_type              destination_type


  boolean             int:- (0,1)
                            float:- (0.0,1.0)
                          complex:-(0j,1+0j)
                          str:-(pushed the data into single quote )
 
                          list
                          tuple -directly we cannot typecat the svot
                          set     into collection
                          
                         dict:- IT store value in key and value pair




# complex to other data type

source_type              destination_type


   complex                 int:- just beqause of imaginary term
                            float:- (0.0)
                          bool
                          str:-(pushed the data into single quote )
 
                          list
                          tuple -directly we cannot typecat the svot
                          set     into collection
 
                         dict:- IT store value in key and value pair




# string to other data type

source_type              destination_type


   string                 int:-
                          float:- send the value into double quote
                          bool:-
                          complex:-

                          list:- it will separate all the character and put 
                                that in single quote and push it in square braces
                          tuple -it will separate all the character and put 
                                that in single quote and push it in parenthesis braces

                          set     it will separate all the character and put 
                                that in single quote and push it in curly braces

 
                         dict:- IT store value in key and value pair



# list to other data type

source_type              destination_type


   list                   int:-
                          float:- not turn
                          bool:-
                          complex:-

                          string:- it will   push whole square braces in the 
                                   double quote 
                          tuple -it will  remove square push the data 
                                   in parenthesis braces

                          set     it will  remove square push the data 
                                   in  curly braces

 
                         dict:- IT store value in key and value pair if the values store in nested
                                 type and values only contain 2 character or element then it will work only
                                 n=[[99,80],('hi','by')]
                                    dict(n)
                                  {99: 80, 'hi': 'by'}



# tuple to other data type

source_type              destination_type


   tuple                   int:-
                          float:- not turn
                          bool:-
                          complex:-

                          string:- it will   push whole parenthesis braces
                                    in the double quote
                                    
                          list -it will  remove parenthesis braces the data 
                                   in  square push

                          set     it will  remove parenthesis braces and add  the data 
                                   in  curly braces

 
                         dict:- IT store value in key and value pair if the values store in nested
                                 type and values only contain 2 character or element then it will work only
                                 n=[[99,80],('hi','by')]
                                    dict(n)
                                  {99: 80, 'hi': 'by'}




 # set to other data type

source_type              destination_type


   set                    int:-
                          float:- not turn
                          bool:-
                          complex:-

                          string:- it will   push whole curly braces
                                    in the double quote
                                    
                          list -it will  remove curly braces
                                       push the data  in  square bracws
                                  

                          tuple     it will  curly braces
                                    push the data in  parenthesis
                                  

 
                         dict:- IT store value in key and value pair if the values store in nested
                                 type and values only contain 2 character or element then it will work only
                                 n=[[99,80],('hi','by')]
                                    dict(n)
                                  {99: 80, 'hi': 'by'}



# dictionary to other data type






d={'a':11,'b':22,'c':33,'d':4}
tuple(d)
('a', 'b', 'c', 'd')
tuple(d.values())
(11, 22, 33, 4)
set(d)
{'b', 'c', 'a', 'd'}
set(d.values())
{33, 11, 4, 22}
list(d)
['a', 'b', 'c', 'd']
\
list(d.values())
[11, 22, 33, 4]

if we want both

set(d.items())
{('c', 33), ('d', 4), ('a', 11), ('b', 22)}

m={'l':99,9.0:99,'hi':66}
m
{'l': 99, 9.0: 99, 'hi': 66}
str(m)
"{'l': 99, 9.0: 99, 'hi': 66}"
list(m)
['l', 9.0, 'hi']
set(m)
{'hi', 9.0, 'l'}
tuple(m)
('l', 9.0, 'hi')



#                                               copy operation


it is process of copy the content  of one variable to another variable

when  we want modification in our data but we don't want to change the real data then we use copy operation

1.normal copy

2.shallow copy

3.deep copy

#                                                 normal copy 
1.normal copy

        it will copy the address of the data from one variable to another variable 

syntax :- dest_var=source_val
 l= d
l
{'a': 11, 'b': 22, 'c': 33, 'd': 4}
d
{'a': 11, 'b': 22, 'c': 33, 'd': 4}

address
id(l)
1523864436672
id(d)
1523864436672


if you perform operation on 1 variable it will affect the another one

when we add or remove element the address of the elements is same
d
{'a': 11, 'b': 22, 'c': 33, 'd': 4}
l=[99,88,99,88]
l.append('hi')
l
[99, 88, 99, 88, 'hi']
id(l)
1523864511104
l.append('no')
l
[99, 88, 99, 88, 'hi', 'no']
id(l)
1523864511104  

l.remove('no')
l
[99, 88, 99, 88, 'hi']
id(l)
1523864511104

#                                                 shallow copy


it will copy the value space off one variable to another variable

syntax : dest_var=source_var.copy()

z=l.copy()
id(l)
1523864511104
z=l.copy()
id(z)
1523864556544
l.append('ji')
l
[99, 88, 99, 88, 'hi', 'ji']
z
[99, 88, 99, 88, 'hi']
l.remove(99)
l
[88, 99, 88, 'hi', 'ji']
z
[99, 88, 99, 88, 'hi'].





l
['hi', False, [2, 3, 4], 77, 'kk']
n
['hi', True, [2, 3, 4], 9.9]


l[-3][-2]=99
l
['hi', False, [2, 99, 4], 77, 'kk']
z
[99, 88, 99, 88, 'hi']
n
['hi', True, [2, 99, 4], 9.9]


ex
lst=[True,'hi',33,3.4,7-2j]

```text
variable_space                                      value_space

  lst                                                 |True|0x11|33|3.4|7-2j|
0x55
```

ex
t=[33,42,4.6,(8-2),True]

```text
variable_space                                      value_space

  t                                                 |33||42|4.6|8-2j|True|
0x55
```

t=[33,42,4.6,(8-2),True]
z=t.copy()
z
[33, 42, 4.6, 6, True]
t
[33, 42, 4.6, 6, True]
t[1]='no'
t
[33, 'no', 4.6, 6, True]
z
[33, 42, 4.6, 6, True]


ex

a=[3.4,66,True,[2,33,444],(2,3j),'hi']
```text
variable_space                                      value_space

  a                                                 |3.4||66|True|0x33|2-3j|0x11|
0x55                                                  
                                                       0x33                0x11
 
                                                    |2|33|444|           |h|i|
```

a[-2]=False
a
[3.4, 66, True, [2, 33, 444], False, 'hi']
b
[3.4, 66, True, [2, 33, 444], (2, 3j), 'hi']


[3.4, 66, True, [2, 33, 444], False, 'hi']
a[-3][-1]
444
a
[3.4, 66, True, [2, 33, 444], False, 'hi']
b
[3.4, 66, True, [2, 33, 444], (2, 3j), 'hi']
a[-3][-1]=99
a
[3.4, 66, True, [2, 33, 99], False, 'hi']
b
[3.4, 66, True, [2, 33, 99], (2, 3j), 'hi']
 
# drwaback/note/
it will not support nested collection (when u try to change the value from the nested collection it will change the value from both the lists )

#                                                     Deep copy


deep copy:-
            it will copy the content  of value space from one variable to another variable


syntax
      import copy
            dest_var=copy.deepcopy 


ex
 lst=[22,True,'hi',3.4,2-3j,[1,2,3]]

```text
variable_space                                      value_space

                                                       0x55
  lst                                                 |22|True|0x11|3.4|2-3j|0x33|
0x55                                                  
                                                       0x33                0x11
 
                                                    |1|2|3|               |h|i|
```



lst=[22,True,'hi',3.4,2-3j,[1,2,3]]
import copy
st=copy.deepcopy(lst)
st
[22, True, 'hi', 3.4, (2-3j), [1, 2, 3]]
lst
[22, True, 'hi', 3.4, (2-3j), [1, 2, 3]]


lst[-1][0]=10
lst
[22, True, 'hi', 3.4, (2-3j), [10, 2, 3]]
st
[22, True, 'hi', 3.4, (2-3j), [1, 2, 3]]

#it will support nested collection (when u try to change the value from the nested collection it will not change the value from only one the lists 
which we give )




#                                                    operators
these are the symbols that are use to perform the operations or specific task 



5+2=7

(5,2) is operands and (+,=)is operators (7) result 


# types of operators

1.Arthmetic operator(+,-,*,/,//,%,**)
2.relational/comparison op(==,!=,>,<,>=.<=)
3.logical(and,or,not)
4.assignmeant(=)
5.bitwise(&,|,~,<<,>>)
6.membership(in,not in)
7.identity(is,is not)

#                                       Arithmetic operator(+,-,*,/,//,%,**)

(+):- it is use to give the sum of values
syntax : operand1 + operand2
 we can perform addition operation  with respect to single val data type  single val data type
we can not perform addition operation  with respect to single val data type and collection

when it comes to collection datatype the addition operator will act as a concatenation operator 

# concatenation:- ,merging of 2 or more collection 

(-)minus


4-2+2J
(2+2j)
4-9-2J
(-5-2j)
9-26-9J
(-17-9j)


it will remove the same value from the set if we do minus  AND show only the  first set

it is used to find out difference between 2 operands
it will not support any collection data type except set

{9,8,0,4}-{4,5,6}
{0, 8, 9}


(*)
 it used to get product of 2 operands
op1*op2

we can perform multiplication operator on every single value data type 

we can perform operation with respect to collection and only with integer except set and dictionary and in others it will merge the both collection


(/)

sub type of division
a.True division(/)
b.floor division(//)
c.modules(%)

it will return question as an result 

99/3
33.0

155/2.3
67.3913043478261
 it will support every single value data type 

floor division 
 it will return the question part without the decimal values

IT WILL SUPPORT all the single value data type except complex

modules()
it will return reminder  as a result 

99%8
3

it will support all single value except complex

power(**)

it is used to perform exponential operation

SYN	
op1**n

7**2
49
5**4
625

2**5
32
2.3**2.9

it will not support any collection data type 

#                                           relational/comparison


relational
 it is used to identify the relationship between two or more operators 
	
equal to equal(==)
2.not equal to(!=)
3.greater than(>)
4.smaller than(<)
5.greater than equal to(>=)
6.smaller than equal to(<=)

# it will always return the answer in Boolean fromat

1.equal to equal(==)

it will return True when both the operands are equal 

op1==op2

2.not equal to(!=)
it will return True when both the operands are not equal
op1!=op2

3.greater than(>) 
it will return true if op1 IS greater than op2

op1>op2
when it comes to string it will check ASCCI values 
rue
'hello'>'hi'
False
'hi'>'hello'
True
'yes'>'no'
 IN SET ITS SAY FALSE BEQUASE ITS UNOREDERD 
 


4.smaller than(<)
it will return true if op1 SMALLER than op2

6<8
True

when it comes to string it will check ASCCI values 

'HI'<'Z'
True
'Z'<'HI'
False
 
when its come to list its check the ASCCI VALUE OF FIRST LETTER IN LIST
[6,2,3]<[9,6]
True
[77,2,3]<[9,6]
False
[10,2,3]<[9,6]
False
list
[10,2,3]<[10,6]
True
tuple and set
{2,5,6}<{1,1,1}
False
(1,2,3)<(1,1,1)
False

5.greater than equal to(>=)
it will return true if op1 greater  than or equal op2

when it comes to string it will check ASCCI values 


2>=9
False
99>=2
True
2.5>=1.5
True

99>=True
True
99>=False
True
0>=True
False

(1-9j)>=(1-7j)
Traceback (most recent call last):


False
(1,2,3)>=(1,1,1)
True
(1,99,77)>=(99,77,88)
False

string 
'hi'>='bye'
True
'hi'>='z'
False



6.smaller than equal to(<=)

when it comes to string it will check ASCCI values 

it will return true if op1 smaller  than or equal op2
{1,2,33}>={1,2,4}
False
{1,2,33}<={1,2,4}
False
(1,99,77)<=(99,77,88)
True
(1,2,3)<=(1,1,1)
False
'hi'<='z'
True
True
0<=True
SyntaxError: multiple statements found while compiling a single statement
0<=True
True
99<=True
False
1>=True
True



#                                              logical operator


1.logical AND
2.LOGICAL OR
3.LOGICAL NOT


1.logical AND
 IT WILL RETUREN TRUE IF BOTHE OPERANDS ARE TRUE
 SYNTAX :- OP1 AND OP2

#Note
 if op1 is false
result will be op1 

if op1 is true then 
result will be op2

ex 
6 and 9
9
0 and 9
0
88 and 99 and 77 and 70
70
 True and True

True

False and False

False

2.LOGICAL OR
 it will return true if any operand  is  true 

99 or 0
99
0 or 99
99

0 or False or 0 or 99
99


3.Logical not
syntax :- 
       not op
 if the operand is true it will make it False, and 
if the operand is  False it will make it True

not True
False
not False
True
not 5
False
not 0
True

#                                              bitwise operator
2⁹    2⁸    2⁷    2⁶    2⁵    2⁴    2³    2²    2¹    2⁰
512   256   128   64    32    16     8     4     2     1   


### How to Convert a Decimal Number into Binary

To find the binary equivalent of any decimal number, we use the **addition method**.

**Example: Convert decimal number 10 into binary.**

**Step 1:** First, write the powers of 2 from right to left.

2⁷   2⁶   2⁵   2⁴   2³   2²   2¹   2⁰

128   64   32   16    8     4     2     1

**Step 2:** Select the numbers whose addition gives us 10.

8 + 2 = 10

**Step 3:** Put 1 below the selected numbers and 0 below the remaining numbers.

128   64   32   16    8    4    2    1

  0     0     0     0     1    0    1    0

**Step 4:** Read the 0s and 1s from left to right.

**Answer: (10)₁₀ = (1010)₂**

**Remember:**
- Selected number = 1
- Not selected number = 0

This is how we convert a decimal number into binary using the powers of 2 method.

this is the binary number for 10

# 5.bitwise(&,|,~,<<,>>)

.its work with binary numbers 
.compulsory we use integer

bin(num)its show binary from of number
type of bitwise

bitwise   and (&)
bitwise or (|)
bitwise not(~)
bitwise xor(^)
bitwise left shift(<<)
bitwise right shift(>>)

bitwise   and (&)

it will return true if the both operands are true 

bitwise or (|)

it will return true if the one of the operands is true 

bitwise not(~)
syntax
 ~op1
result -(op1+1)

bitwise xor(^)
mandatory any one operand should be true then only it will return true 

bitwise left shift(<<)
 op<<n (n must be a integer)

7 <<2
28 it will shift the binary number 2 times and write zero at that time 

bitwise right shift(>>)
op>>n (n must be a integer)
2>>1
1
32>>2
8

10>>2
2
 it will shift the binary number 2 times and write zero at that time and eliminate the binary num which go to right side


#                                              assignment operator

4.assignmeant(=)

it used to assign values with a variable

a=2
a
2


a=a+1         a+=1
a              a
4              3




a-=1
a
3
a*=2
a
6
a



#                                                   membership operators

membership operators (in, not in)

membership operator it is used to check whether the value is present in the collection or not 

1.in
2.not in   

1.in 

it will return true if the value is present in the collection 

syntax 
      val in collection 


'h' in 'hello'

True

9 in [8,44,22,99,66]
False 


9 in [8,44,22,99,66,9]
True

'hi' in'helloi'
False
'hi' in 'hielloi'
True

[12] in [11,[12]]
True
'Hi' in 'hi'
False
 
2.not in/

it will return true if value is not present in the collection

value not in collection
#                                                      identity operator

7.identity(is,is not)

it is used to identify weather both the operand are pointing to the same memory address or not

1.is 
it will written true if the both the operands are pointing to the same memory address 

syntax op1 is op2  

a
22
b
22
a is b
True
id(a)
140732301518408
id(b)
140732301518408

2.is not 
it will written true if the both the operands are pointing to the different memory address 

syntax op1 is not op2 


#                                         Input and output statement 




input
      :- input is a function that allows us to take the data from the user to perform the operations 

syntax :- var =input('prompt')

b=input('enter the data :')
print(b)



NOTE :

. as a developer we should pass a prompt in input function 

.input function will except the data by default in string(str)

. we can only type cast the input into single value data type
.

# eval () function-

eval () :- eval function will except the input in its actual data type

12:45 AM 12/22/2026
enter name 'vishwaprasad wadekar'
vishwaprasad wadekar
<class 'str'>


# output statement
it is the result which we display on screen 

print() :- it used to display the output on output screen  

-------------default behavior 

by default separator is space 
a=10
b='hello'
c=[1,2,3,4,5]
print(a,b,c)

result
10 hello [1, 2, 3, 4, 5]

we can change the behavior of the separator with the help of (sep='  ') 
a=10
b='hello'
c=[1,2,3,4,5]
result
10_hello_[1, 2, 3, 4, 5]

by default at end it push  the curser to  next line 

end=''
a=10
b='hello'
c=[1,2,3,4,5]
print(b,end = "%")
print(a,end = "%")
print(c)
o/t
hello%10%[1, 2, 3, 4, 5]


#                                                control    statements

 These are the statements which are used to control  the flow of execution


                                                 CONTROL STATEMENT
                                                        |
                                                        |
             ____________________________________________________________________________________________
              |                                                                                        |
              |                                                                                        | 
            Conditional statement/decisional stat                                                   loping stat
               |                                                                                       |
               |-simple if                                                                             |-while loop
               |-if else                                                                               |-for loop
               |-elif
               |-nested if 


#                                              conditional statement

conditional stat :- these are the statements which is used to control  the flow of the execution based on condition  

# simple if

simple if 
 it will execute true statement block if the condition is true other wise it will ignore the true statement block 

syntax

if   condition:
   |     |
 <-->   tsb
the space between if and condition is called tsb
   and if condition is false then it ignore the true condition


 if condition------>false       
   |                 |            
   |                 |           
 tsb              ignore tsb    


# write a program to check number is even
a=int(input("enter the number")) 
if a%2 ==0:
   print("the number is even ",a)
