# - Base
- A base is the number of different symbols/numbers used to represent numbers in a system of counting. Base 10, the system that we use in day-to-day life uses 0-9 to represent numbers. Base 2 on the other hand only uses 0 and 1 to represent the same numbers represented in Base 10. All of the same numbers can be represented regardless of what base you use, it’s simply a matter of how the number is displayed.
- In base 10 the number turns over once all 9 different numbers have been used. For example, to get to the number 9 all digits from 0 to 9 have been used, because that is the max amount of numbers/symbols in the system that can be used, the system is reset and the 9 goes back to being 0, with the process starting over at 1 in the tens place, leaving us with the number 10. The same logic applies to all other bases. I.e: in base 2, once you have 1 that is the max amount of symbols that can be used, therefore it resets back to the first number, and the change is carried over to the next place, leaving us with 10 in binary, or the number 2 in decimal.
# - Decimal
- Decimal is a number system that utilizes the numbers 0-9.
# - Binary
- Binary is a number system that utilizes the numbers 0-1.
# - Octal
- Octal is a number system that utilizes the numbers 0-8.
# - Hexadecimal
- Hexadecimal is a number system that utilizes the numbers 0-9 as well as the characters A - F.
# - Converting Hexadecimal to Binary
- When converting binary to hexadecimal, even though in decimal 1010 would represent the number 10, because hexadecimal uses the letters A - F to represent numbers after 0-9 are used, 1010 would represent A in hexadecimal. This logic applies to any other number up to 15 in decimal, as the system resets afterward.
# - Word
- Word is a type of data with a specific amount of bit length that can be processed by a CPU at one time. A decade or two ago most computers were 32 bit, but most have now shifted to 64 bit.
- The leftmost bit is the most significant bit and the rightmost bit is the least significant bit.
# - Unsigned Encoding
- Regardless of the number of bits a system has each number within 0 to 2^x-1 will have a unique bit pattern.
# - Two’s Complement Encoding for Signed Numbers
- When representing a negative value most computers use a type of encoding where the most significant bit has a negative weight. All negative numbers have a 1 in the most significant bit, and all positive numbers will have a 0 in the most significant bit. Whereas Unsigned Encoding can only represent positive numbers from 0 to 2^x-1, Two’s Complement Encoding can represent numbers from -2^(x-1) to 2^(x-1) - 1 (???).
In the example given in the resource, the binary number given is 1011. Typical this would represent 11 in decimal. However going by the logic of Two’s Complement, because the most significant bit is negative, instead of being 8 in decimal it becomes -8. All of the other bits stay positive, and as such 1011 is -5 with Two’s Complement encoding.
# - Zero Extension
- To convert a number with x bits to a number with more than x bits, all that has to be done is to add 0’s to the left of the number until the number of digits is equal to the number of bits.
# - Sign Extension
- (???) Sign extension is used to convert a two’s complement number with x bits to a number with more than x bits. This is done by inverting every 1 and 0 and adding one to the result. The most significant bit is then copied x amount of times until the amount of digits matches the bit number.
