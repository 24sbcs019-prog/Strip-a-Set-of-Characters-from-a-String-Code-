# Strip-a-Set-of-Characters-from-a-String-Code-
def strip_chars(string, chars):
    return "".join(c for c in string if c not in chars)

print("\nOriginal String:")
print("The quick brown fox jumps over the lazy dog.")
print("After stripping a,e,i,o,u")
print(strip_chars("The quick brown fox jumps over the lazy dog.", "aeiou"))
print()

Output:
Original String:
The quick brown fox jumps over the lazy dog.
After stripping a,e,i,o,u
Th qck brwn fx jmps vr th lzy dg.
