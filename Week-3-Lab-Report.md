# Part1

```
import java.io.IOException;
import java.net.URI;
import java.util.ArrayList;

class Handler implements URLHandler {
    // The one bit of state on the server: a number that will be manipulated by
    // various requests.
    ArrayList<String> words;

    public Handler() {
        words = new ArrayList<String>();
    }

    public String handleRequest(URI url) {
        if (url.getPath().equals("/")) {
            return String.format("Hello, you have %d words", words.size());
        } else if (url.getPath().equals("/add")) {
            String[] parameters = url.getQuery().split("="); // {"s", "anewstringtoadd"}
            if (parameters[0].equals("s")) {
                words.add(parameters[1]);
                return String.format("You added %s", parameters[1]);
            }
            return "404 Not Found!";
        } else if (url.getPath().equals("/search")) {
            String[] parameters = url.getQuery().split("="); // {"s", "app"}
            if (parameters[0].equals("s")) {
                String ret = ""; // "" -> " pineapple" -> " pineapple apple"
                boolean found = false;
                for (String word : words) {
                    if (word.contains(parameters[1])) {
                        found = true;
                        ret += (" " + word);
                    }
                }
                if (found == true) {
                    return String.format("Word list:%s", ret);
                }
                else {
                    return "Nothing";
                }
            }
            return "404 Not Found!";
        } else {
            return "404 Not Found!";
        }
    }
}

class SearchEngine {
    public static void main(String[] args) throws IOException {
        if(args.length == 0){
            System.out.println("Missing port number! Try any number between 1024 to 49151");
            return;
        }

        int port = Integer.parseInt(args[0]);

        Server.start(port, new Handler());
    }
}
```

## /add
[[https://github.com/jaihongoh/cse15l-lab-reports/blob/main/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-10-14%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%2012.04.32.png]]

* call handleRequest(“/add?s=anewstringtoadd”)
* words == {“anewstringtoadd”}

## after add 3 words
[[https://github.com/jaihongoh/cse15l-lab-reports/blob/main/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-10-14%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%2012.06.44.png]]

* call handleRequest(“/“)
* words == {“anewstringtoadd”, “pineapple”, “apple”}

## /search
[[https://github.com/jaihongoh/cse15l-lab-reports/blob/main/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-10-14%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%2012.07.13.png]]

* call handleRequest(“search?s=app”)
* words == {“anewstringtoadd”, “pineapple”, “apple”}
* ret == “ pineapple apple”
* if no search word is found, return "nothing"

# Part2
## ArrayExamples.java
### The failure-inducing input
* averageWithoutLowest({5.3, 2.7, 1.4, 1.4})
### The symptom
* expected: (5.3+2.7+1.4)/3
* actual: (5.3+2.7)/3
### The bug
```
    double sum = 0;
    for(double num: arr) {
      if(num != lowest) { sum += num; }
    }
```
* To leave out the lowest number, compare 'num' to 'lowest'.
* Two repeated lowest numbers gets removed from the sum.
* fix: 
```
    double sum = 0;
    for(double num: arr) {
      sum += num;
    }
    sum -= lowest;
```
## ListExamples.java
### The failure-inducing input
* filter({"apple", "banana", "kiwi", "ant"}, 'StringChecker which filters words starting with "a"')
### The symptom
* expected: {"apple", "ant"}
* actual: {"ant", "apple"}
### The bug
```
result.add(0, s);
```
* this method inserts 's' at the first position in this list.
* second word comes to the first index 
* fix:
```
result.add(s);
```