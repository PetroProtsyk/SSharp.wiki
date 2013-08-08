# Constants #

    Boolean = True | False;
    Object = null;

String constants must be in single ' ' or double " " quotes. Example: `s='Hello'`;

There is a special case for creating char constants. Because Script.NET uses both type of brackets for strings any of the following constructions will create a single char string:

    a = 'a';
    a = "a";

Thus, there is a default function char(string) which may be used to create chars:

    c = char("c");

The S# parser supports following number formats:

    //Hex
    h = 0xAAFFAA;
    //Unsigned int
    u = 3u;
    //long
    l = 31231231278l;
    //unsigned long
    ul = 23423234548ul;
    //Double
    d = 3.2312d;
    //Single, Float
    f = 3424.123f;
    //Decimal
    m = 23123.25434543m;
    //Double with exponent
    n1 = 4e+3;
    n2 = 6.32e-3;