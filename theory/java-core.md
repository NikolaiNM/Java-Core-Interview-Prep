# Java Core — теория и примеры

Конспект пополняется по мере подготовки. Здесь собраны краткие опорные правила и примеры; это не замена самостоятельному объяснению темы.

## Интерфейсы

### Default-метод одного интерфейса

Интерфейс может содержать `default`-метод с реализацией. Класс, который реализует такой интерфейс, может использовать унаследованную реализацию, не переопределяя метод.

```java
interface A {
    default void show() {
        System.out.println("A");
    }
}

class B implements A {}

// new B().show(); // выведет A
```

### Конфликт default-методов

Если класс реализует два интерфейса с одинаковыми default-методами, он должен явно разрешить конфликт, переопределив метод.

```java
interface A {
    default void show() { System.out.println("A"); }
}

interface C {
    default void show() { System.out.println("C"); }
}

class B implements A, C {
    @Override
    public void show() {
        A.super.show(); // можно выбрать реализацию A
    }
}
```

Вместо вызова `A.super.show()` можно написать собственную реализацию.

### Абстрактные методы интерфейса

Метод интерфейса без реализации задаёт контракт. Обычный (не abstract) класс, реализующий интерфейс, обязан предоставить реализацию всех его абстрактных методов. Абстрактный класс может отложить реализацию.

```java
interface A {
    void show();
}

abstract class B implements A {
    // Реализацию show() можно оставить наследникам
}

class C extends B {
    @Override
    public void show() {
        System.out.println("C");
    }
}
```

## Абстрактные классы

### Что может содержать абстрактный класс

Абстрактный класс может содержать:
- поля и конструкторы;
- обычные методы с реализацией (в том числе static);
- абстрактные методы без реализации.

Абстрактный класс нельзя создать напрямую через `new`, даже если в нём нет ни одного абстрактного метода. Модификатор `abstract` сам по себе запрещает создание экземпляра этого класса.

### Зачем объявлять класс abstract, если в нём нет абстрактных методов

Такой класс может быть общей базой для наследников: хранить общие поля и реализованные методы, задавать общую структуру и избавлять от дублирования. При этом `abstract` запрещает создавать экземпляр базового класса напрямую, если по смыслу он является только общей заготовкой, а не самостоятельным объектом.

```java
abstract class BasePage {
    public void open() {
        System.out.println("Opening page");
    }

    public void close() {
        System.out.println("Closing page");
    }
}

// BasePage page = new BasePage(); // ошибка: нельзя создать abstract-класс
class LoginPage extends BasePage {}

// LoginPage page = new LoginPage(); // допустимо
```

### Абстрактный метод и конкретный наследник

Если класс наследуется от абстрактного класса и сам не объявлен `abstract`, он обязан реализовать все унаследованные абстрактные методы.

```java
abstract class BasePage {
    public void open() {
        System.out.println("Open");
    }

    public abstract void check();
}

class LoginPage extends BasePage {
    @Override
    public void check() {
        System.out.println("Check login page");
    }
}
```

Если `LoginPage` не реализует `check()`, он должен быть объявлен как `abstract`; иначе код не скомпилируется.

### Важное различие: тип ссылки и реальный объект

Абстрактный класс нельзя инстанцировать напрямую, но переменная типа абстрактного класса может ссылаться на экземпляр конкретного наследника.

```java
abstract class Animal {
    public abstract void makeSound();
}

class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Woof");
    }
}

Animal animal = new Dog();
animal.makeSound(); // Woof
```

Здесь создаётся объект `Dog`, а не `Animal`. Тип ссылки `Animal` определяет, к каким членам объекта можно обращаться на этапе компиляции; переопределённый метод вызывается по фактическому типу объекта.

## Приведение типов и instanceof

```java
Animal animal = new Dog();
Dog dog = (Dog) animal; // успешно
```

Если фактический объект несовместим с типом приведения, например Cat вместо Dog, приведение может скомпилироваться, но при выполнении возникнет `ClassCastException`.

`instanceof` проверяет, является ли объект экземпляром указанного типа или его подтипа. Для `null` результат всегда `false`.

```java
Animal animal = null;
System.out.println(animal instanceof Dog); // false
Dog dog = (Dog) animal; // допустимо, dog == null
dog.bark(); // NullPointerException
```

Приведение не меняет фактический объект. Приведение null к ссылочному типу допустимо; исключение в примере возникает при вызове метода через null.

## Статус вопросов

Вопросы о ссылке абстрактного типа, фактическом объекте, приведении и `instanceof` разобраны. Текущий прогресс и следующие шаги — в `progress/checkpoint.md`.
