# This is a showcase of what I learned through FreeCodeCamp Front End Development Course (Intermediate Algorithms)

This is only a small sample of the complete intermediate algorithm section and what code I used to solve them.

### Roman Numeral Converter

Convert the given number into a roman numeral.

    function romanChanger(num){//returns array of the roman numeral and leftover number
      var numberArray = [];
      if(num >= 1000){
        numberArray.push(num - 1000);
        numberArray.push("M");
        return numberArray;
      }
      else if(num >= 900){
        numberArray.push(num - 900);
        numberArray.push("CM");
        return numberArray;
      }
      else if(num >= 500){
        numberArray.push(num - 500);
        numberArray.push("D");
        return numberArray;
      }
      else if(num >= 400){
        numberArray.push(num - 400);
        numberArray.push("CD");
        return numberArray;
      }
      else if(num >= 100){
        numberArray.push(num - 100);
        numberArray.push("C");
        return numberArray;
      }
      else if(num >= 90){
        numberArray.push(num - 90);
        numberArray.push("XC");
        return numberArray;
      }
      else if(num >= 50){
        numberArray.push(num - 50);
        numberArray.push("L");
        return numberArray;
      }
      else if(num >= 40){
        numberArray.push(num - 40);
        numberArray.push("XL");
        return numberArray;
      }
      else if(num >= 10){
        numberArray.push(num - 10);
        numberArray.push("X");
        return numberArray;
      }
      else if(num >= 9){
        numberArray.push(num - 9);
        numberArray.push("IX");
        return numberArray;
      }
      else if(num >= 5){
        numberArray.push(num - 5);
        numberArray.push("V");
        return numberArray;
      }
      else if(num >= 4){
        numberArray.push(num - 4);
        numberArray.push("IV");
        return numberArray;
      }
      else{
        numberArray.push(num - 1);
        numberArray.push("I");
        return numberArray;
      }
      return numberArray;
    }

    function convertToRoman(num) {
      var resultArray = [];
      var lastRoman = "";//final string
      if(num <= 0){//checks if number is valid
        return undefined;
      }
      while (num > 0){//keeps lowering til it reaches 0
        resultArray = romanChanger(num);
        num = resultArray[0];
        lastRoman += resultArray[1];
      }
      return lastRoman;
    }

Test Strings(any number will do)

45 // "XLV"

3999 //"MMMCMXCIX"


**Review from me**

Difficulty: 3/5 ***

**My thoughts**
Main problem was not understanding how roman numerals work.  After seeing a pattern on how roman numeral works, I decided to minus the biggest number of a roman letter as possible and keep decrementing until it reaches 0. 


### Spinal Case

Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

    function spinalCase(str) {
      //uses regex expressions to solve algorithm
      return str.replace(/(?!^)([A-Z])/g, ' $1')
                .replace(/[_\s]+(?=[a-zA-Z])/g, '-').toLowerCase();
    }

**Review from me**

Difficulty: 2/5 **

**My thoughts**
After thinking it through, I figured the core problem can be fixed through regex, and it became easy after that.

Test String

"AllThe-small Things"// "all-the-small-things"


### Pig Latin

Translate the provided string to pig latin.

    function isVowel(string,int){
      //checks if letter is a vowel
      var vowels = ['a',"e","i","o","u"];
       for(var i = 0;i<vowels.length;i++){
        if(string.charAt(int) == vowels[i]){
          return true;
        }
      }
      return false;
    }

    function translatePigLatin(str) {
        var consts = "";//keeps track of constants to add at the end
      for(var i = 0; i < str.length;i++){
        if(isVowel(str,i) === true && i === 0){//if beginning is vowel simple change
          return str + "way";
        }
        else if(isVowel(str,i) === false){//add letter to const str if not vowel
          consts += str.charAt(i);
        }
        else{
          return str.slice(i) + consts + "ay";//move constants at the very end + "ay"
        }
      }
    }


**Review from me**

Difficulty: 3/5 ***

**My thoughts**
I took this one step at a time.  I coded each rule on its own, so moving constants at the very end.  Each check condition eventually got fixed.  At the end a bug occurred where one answer passes two conditions which I fixed after figuring out where the problem was located

Test Strings(any word will do)

"glove" // oveglay

### Binary Agents

Return an English translated sentence of the passed binary string.
The binary string will be space separated.

    function binaryAgent(str) {
      var x = str.split(" ");
      var codesTransl = [];//all decimals after translation from binary
      var finalStr = "";
      for(var i = 0; i<x.length;i++){
        var digit = parseInt(x[i],2);//change the binary string to decimal
        codesTransl.push(digit);
      }
      for(var k = 0;k<codesTransl.length;k++){//convert decimals to letters
        finalStr+= String.fromCharCode(codesTransl[k]);
      }
      return finalStr;
    }


**Review from me**

Difficulty: 2.5/5 **

**My thoughts**
I decided to separate the task into two steps. At one step I will translate the binary strings into integers. After they were integers, I will look it up through charcode method to determine which letter it is and add it to the final string.


Test Strings

"01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111" // "Aren't bonfires fun!?"