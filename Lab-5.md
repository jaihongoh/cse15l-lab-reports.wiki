```#!bin/bash

set -e

rm -rf student-submission
rm -rf test
git clone $1 student-submission

F=student-submission/ListExamples.java
if [ -f "$F" ]; then
  echo "$F exists"
else
  echo "$F doesn't exist"
  exit 1
fi

mkdir test
cp ./student-submission/ListExamples.java test
cp ./TestListExamples.java test
cp -r lib test
cd test

set +e
javac -cp .:lib/hamcrest-core-1.3.jar:lib/junit-4.13.2.jar *.java
javac ListExamples.java
if [ $? -eq 0 ]; then
  echo "Compilation successful"
else
  echo "Compilation failed"
  exit 1
fi

java -cp .:lib/hamcrest-core-1.3.jar:lib/junit-4.13.2.jar org.junit.runner.JUnitCore TestListExamples 2>&1 | tee -a error-output.txt
RESULT=$(grep FAILURE error-output.txt)

if [[ -z "$RESULT" ]]; then
  echo "Execution successful"
else
  echo "Execution failed"
  exit 1
fi
```

## https://github.com/ucsd-cse15l-f22/list-examples-subtle
<img width="823" alt="스크린샷 2022-11-29 오전 3 07 34" src="https://user-images.githubusercontent.com/114672327/204349409-98cb0064-f6f2-43eb-9600-7b887af761c0.png">

## https://github.com/ucsd-cse15l-f22/list-examples-subtle
<img width="859" alt="스크린샷 2022-11-29 오전 3 08 03" src="https://user-images.githubusercontent.com/114672327/204349484-9f6bee9e-882f-46f4-854f-3758c0d8a311.png">

<img width="854" alt="스크린샷 2022-11-29 오전 3 08 42" src="https://user-images.githubusercontent.com/114672327/204349611-154e7c70-e9d0-4303-b7c6-ff0297ae9358.png">
