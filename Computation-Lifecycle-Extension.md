## Description

The extension provides computation container being able to manage execution of computations. The provided services are placed in `ApplicationScope`.

## Maven Dependency

    <dependency>
        <groupId>org.sybila.parasim.extension</groupId>
        <artifactId>computation-lifecycle-impl</artifactId>
        <version>${parasim.version}</version>
    </dependency>

## Usage

The usage is described in [Compuation Model](https://github.com/sybila/parasim/wiki/Computation-Model). You have to define type of the used executor by [`@RunWith`](https://github.com/sybila/parasim/blob/master/extensions/computation-lifecycle-api/src/main/java/org/sybila/parasim/computation/lifecycle/api/annotations/RunWith.java) annotation in the class definition level.