# Dart 기본 문법

### 변수 선언

```dart
var name = 'John'; // var를 사용하여 명시적으로 타입을 지정하지 않고 변수를 선언할 수 있음.

String name = 'John'; // 명시적으로 자료형 선언

final age = 30; // 상수
int age = 30; // 정수형 변수 선언
double pi = 3.14; // 실수형 변수 선언
bool isAdult = true; // 부울 변수 선언

```

## 제어 구조

### 조건문

```dart
if (condition) {
  // 조건이 참일 때 실행될 코드
} else {
  // 조건이 거짓일 때 실행될 코드
}

// 삼항 연산자
condition ? expression1 : expression2;
```

#### 반복문

##### for 문

```dart
for (var i = 0; i < 5; i++) {
  // 반복 실행될 코드
}
```

##### while 문

```dart
while (condition) {
  // 조건이 참일 동안 실행될 코드
}
```

##### do while 문

```dart
do {
  // 코드 실행 후 조건 확인
} while (condition);
```



## 함수 선언

### 반환값이 있는 함수

```dart
int add(int a, int b) {
  return a + b;
}
```

### 반환값이 없는 함수
```dart
void printMessage(String message) {
  print(message);
}
```

## 클래스 선언

```dart
class Person {
  String name;
  int age;

  // 생성자
  Person(this.name, this.age);

  // 메서드
  void sayHello() {
    print('Hello, my name is $name and I am $age years old.');
  }
}
```

## 리스트와 맵

```dart
List<int> numbers = [1, 2, 3, 4, 5];
List<String> names = ['John', 'Doe', 'Jane'];

Map<String, int> ages = {
  'John': 30,
  'Doe': 25,
  'Jane': 28,
};
```


## 예외 처리

```dart
try {
  // 예외가 발생할 수 있는 코드
} catch (e) {
  // 예외 처리 코드
} finally {
  // 항상 실행되는 코드
}
```
# flutter에서 dart문법 활용

## 위젯 생성

```dart
import 'package:flutter/material.dart';

class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      child: Text('Hello, Flutter!'),
    );
  }
}
```

## 변수와 상수 선언

```dart
import 'package:flutter/material.dart';

class MyWidget extends StatelessWidget {
  final String message = 'Hello, Flutter!';

  @override
  Widget build(BuildContext context) {
    String name = 'John';
    return Container(
      child: Text('$message My name is $name'),
    );
  }
}
```

## 조건문과 반복문

```dart
import 'package:flutter/material.dart';

class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    bool isButtonEnabled = true;

    return Column(
      children: [
        if (isButtonEnabled)
          RaisedButton(
            onPressed: () {},
            child: Text('Enabled Button'),
          )
        else
          Text('Disabled Button'),
        for (int i = 0; i < 5; i++)
          Text('Item $i'),
      ],
    );
  }
}
```

## 클래스와 상속

```dart
import 'package:flutter/material.dart';

class CustomWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      child: Text('Custom Widget'),
    );
  }
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('My App'),
        ),
        body: CustomWidget(),
      ),
    );
  }
}
```