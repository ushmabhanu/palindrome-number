# palindrome-number
class Solution(object):     def isPalindrome(self, x):          # Negative numbers are not palindromes         if x &lt; 0:             return False                  # Convert the number to string and check if it's the same when reversed         return str(x) == str(x)[::-1]
