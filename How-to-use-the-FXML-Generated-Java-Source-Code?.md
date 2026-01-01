# How to use the FXML Generated Java Source Code?
This page explains how you can use the Java Source Code generated from the FXML files.

## First example: no controller class

```fxml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.Spinner?>
<?import javafx.scene.layout.ColumnConstraints?>
<?import javafx.scene.layout.GridPane?>
<?import javafx.scene.layout.RowConstraints?>
<GridPane hgap="4.0" maxHeight="-Infinity" maxWidth="-Infinity" minHeight="-Infinity" minWidth="-Infinity"
          prefWidth="600.0" vgap="2.0" xmlns="http://javafx.com/javafx/17.0.12" xmlns:fx="http://javafx.com/fxml/1">
    <columnConstraints>
        <ColumnConstraints hgrow="NEVER"/>
        <ColumnConstraints halignment="RIGHT" hgrow="SOMETIMES" minWidth="10.0" prefWidth="100.0"/>
    </columnConstraints>
    <rowConstraints>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
    </rowConstraints>
    <children>
        <Label text="Integer spinner:"/>
        <Label text="Double spinner:" GridPane.rowIndex="1"/>
        <Label text="Enum spinner:" GridPane.rowIndex="2"/>
        <Label text="Button:" GridPane.rowIndex="3"/>
        <Spinner fx:id="spinnerInteger" maxWidth="1.7976931348623157E308" GridPane.columnIndex="1">
            <!-- generic 0: java.lang.Integer -->
        </Spinner>
        <Spinner fx:id="spinnerDouble" maxWidth="1.7976931348623157E308" GridPane.columnIndex="1" GridPane.rowIndex="1">
            <!-- generic 0: java.lang.Double -->
        </Spinner>
        <Spinner fx:id="spinnerEnum" maxWidth="1.7976931348623157E308" GridPane.columnIndex="1" GridPane.rowIndex="2">
            <!-- generic 0: java.time.DayOfWeek -->
        </Spinner>
        <Button defaultButton="true" mnemonicParsing="false" onAction="#onButtonClick" text="Trigger some action"
                GridPane.columnIndex="1" GridPane.rowIndex="3"/>
    </children>
    <padding>
        <Insets bottom="8.0" left="8.0" right="8.0" top="8.0"/>
    </padding>
</GridPane>
```

This FXML will reflect to source code similar as in the next code block:
```java
package org.example.fxml.generated;

import java.lang.Double;
import java.lang.Integer;
import java.time.DayOfWeek;
import javafx.event.ActionEvent;
import javafx.event.EventHandler;
import javafx.geometry.HPos;
import javafx.geometry.Insets;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.Spinner;
import javafx.scene.layout.ColumnConstraints;
import javafx.scene.layout.GridPane;
import javafx.scene.layout.Priority;
import javafx.scene.layout.RowConstraints;
import javax.annotation.processing.Generated;


@Generated(value="com.github.bsels.javafx.maven.plugin.io.FXMLSourceCodeBuilder", date="2026-01-01T12:36:50.590532028Z")
public abstract class Temp {


    private final GridPane $internalVariable$000;
    private final ColumnConstraints $internalVariable$001;
    private final ColumnConstraints $internalVariable$002;
    private final RowConstraints $internalVariable$003;
    private final RowConstraints $internalVariable$004;
    private final RowConstraints $internalVariable$005;
    private final RowConstraints $internalVariable$006;
    private final Label $internalVariable$007;
    private final Label $internalVariable$008;
    private final Label $internalVariable$009;
    private final Label $internalVariable$010;
    private final Button $internalVariable$011;
    private final Insets $internalVariable$012;
    protected final Spinner<Double> spinnerDouble;
    protected final Spinner<DayOfWeek> spinnerEnum;
    protected final Spinner<Integer> spinnerInteger;

    protected Temp() {
        $internalVariable$001 = new ColumnConstraints();
        $internalVariable$002 = new ColumnConstraints();
        $internalVariable$003 = new RowConstraints();
        $internalVariable$004 = new RowConstraints();
        $internalVariable$005 = new RowConstraints();
        $internalVariable$006 = new RowConstraints();
        $internalVariable$007 = new Label();
        $internalVariable$008 = new Label();
        $internalVariable$009 = new Label();
        $internalVariable$010 = new Label();
        spinnerInteger = new Spinner<>();
        spinnerDouble = new Spinner<>();
        spinnerEnum = new Spinner<>();
        $internalVariable$011 = new Button();
        $internalVariable$012 = new Insets(8.0, 8.0, 8.0, 8.0);
        $internalVariable$000 = new GridPane();

        super();

        $internalVariable$000.setHgap(4.0);
        $internalVariable$000.setMaxHeight(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setMaxWidth(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setMinHeight(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setMinWidth(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setPrefWidth(600.0);
        $internalVariable$000.setVgap(2.0);
        $internalVariable$001.setHgrow(Priority.NEVER);
        $internalVariable$002.setHalignment(HPos.RIGHT);
        $internalVariable$002.setHgrow(Priority.SOMETIMES);
        $internalVariable$002.setMinWidth(10.0);
        $internalVariable$002.setPrefWidth(100.0);
        $internalVariable$003.setMinHeight(10.0);
        $internalVariable$003.setPrefHeight(30.0);
        $internalVariable$003.setVgrow(Priority.SOMETIMES);
        $internalVariable$004.setMinHeight(10.0);
        $internalVariable$004.setPrefHeight(30.0);
        $internalVariable$004.setVgrow(Priority.SOMETIMES);
        $internalVariable$005.setMinHeight(10.0);
        $internalVariable$005.setPrefHeight(30.0);
        $internalVariable$005.setVgrow(Priority.SOMETIMES);
        $internalVariable$006.setMinHeight(10.0);
        $internalVariable$006.setPrefHeight(30.0);
        $internalVariable$006.setVgrow(Priority.SOMETIMES);
        $internalVariable$007.setText("Integer spinner:");
        GridPane.setRowIndex($internalVariable$008, 1);
        $internalVariable$008.setText("Double spinner:");
        GridPane.setRowIndex($internalVariable$009, 2);
        $internalVariable$009.setText("Enum spinner:");
        GridPane.setRowIndex($internalVariable$010, 3);
        $internalVariable$010.setText("Button:");
        GridPane.setColumnIndex(spinnerInteger, 1);
        spinnerInteger.setMaxWidth(1.7976931348623157E308);
        GridPane.setColumnIndex(spinnerDouble, 1);
        GridPane.setRowIndex(spinnerDouble, 1);
        spinnerDouble.setMaxWidth(1.7976931348623157E308);
        GridPane.setColumnIndex(spinnerEnum, 1);
        GridPane.setRowIndex(spinnerEnum, 2);
        spinnerEnum.setMaxWidth(1.7976931348623157E308);
        GridPane.setColumnIndex($internalVariable$011, 1);
        GridPane.setRowIndex($internalVariable$011, 3);
        $internalVariable$011.setDefaultButton(true);
        $internalVariable$011.setMnemonicParsing(false);
        $internalVariable$011.setOnAction(this::onButtonClick);
        $internalVariable$011.setText("Trigger some action");
        $internalVariable$000.getColumnConstraints().addAll($internalVariable$001, $internalVariable$002);
        $internalVariable$000.getRowConstraints().addAll($internalVariable$003, $internalVariable$004, $internalVariable$005, $internalVariable$006);
        $internalVariable$000.getChildren().addAll($internalVariable$007, $internalVariable$008, $internalVariable$009, $internalVariable$010, spinnerInteger, spinnerDouble, spinnerEnum, $internalVariable$011);
        $internalVariable$000.setPadding($internalVariable$012);
    }

    protected abstract void onButtonClick(ActionEvent param0);

}
```

You can use the class by extending the generated source code.
```java
package org.example.fxml;

import javafx.collections.FXCollections;
import javafx.event.ActionEvent;
import javafx.scene.control.SpinnerValueFactory;

import java.time.DayOfWeek;

public class Temp extends org.example.fxml.generated.Temp {

    public Temp() {
        super();
        SpinnerValueFactory.IntegerSpinnerValueFactory integerSpinnerValueFactory =
                new SpinnerValueFactory.IntegerSpinnerValueFactory(0, 100, 0);
        spinnerInteger.setValueFactory(integerSpinnerValueFactory);

        SpinnerValueFactory.DoubleSpinnerValueFactory doubleSpinnerValueFactory =
                new SpinnerValueFactory.DoubleSpinnerValueFactory(0, 100, 0);
        spinnerDouble.setValueFactory(doubleSpinnerValueFactory);

        SpinnerValueFactory.ListSpinnerValueFactory<DayOfWeek> listSpinnerValueFactory =
                new SpinnerValueFactory.ListSpinnerValueFactory<>(FXCollections.observableArrayList(DayOfWeek.values()));
        spinnerEnum.setValueFactory(listSpinnerValueFactory);
    }

    @Override
    protected void onButtonClick(ActionEvent param0) {
        System.out.printf(
                "Current spinner values:%n- Integer: %d%n- Double: %f%n- Day of the week: %s%n",
                spinnerInteger.getValue(),
                spinnerDouble.getValue(),
                spinnerEnum.getValue()
        );
    }
}
```

## Second example: with controller class

The controller class for the example is:
```java
package org.example.fxml;

import javafx.event.ActionEvent;
import javafx.scene.control.Button;

public class ActionController {

    private Button privateButton;
    public Button publicButton;

    private void privateMethod(ActionEvent event) {
        System.out.println(privateButton.getText());
    }

    public void publicMethod(ActionEvent event) {
        System.out.println(publicButton.getText());
    }

    private void lambdaPrivate() {
        System.out.println("Lambda private");
    }

    public void lambdaPublic() {
        System.out.println("Lambda public");
    }
}
```

The FXML file with buttons:
```fxml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.layout.ColumnConstraints?>
<?import javafx.scene.layout.GridPane?>
<?import javafx.scene.layout.RowConstraints?>

<fx:root maxHeight="-Infinity" maxWidth="-Infinity" minHeight="-Infinity" minWidth="-Infinity" prefHeight="400.0"
         prefWidth="600.0" type="GridPane" xmlns="http://javafx.com/javafx/17.0.12" xmlns:fx="http://javafx.com/fxml/1"
         fx:controller="bs.dummy.ActionController">
    <columnConstraints>
        <ColumnConstraints hgrow="SOMETIMES" minWidth="10.0" prefWidth="100.0"/>
        <ColumnConstraints hgrow="SOMETIMES" minWidth="10.0" prefWidth="100.0"/>
    </columnConstraints>
    <rowConstraints>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
    </rowConstraints>
    <children>
        <Label text="Public button"/>
        <Button fx:id="publicButton" mnemonicParsing="false" onAction="#publicMethod" text="Public button"
                GridPane.columnIndex="1"/>
        <Label text="Private button" GridPane.rowIndex="1"/>
        <Button fx:id="privateButton" mnemonicParsing="false" onAction="#privateMethod" text="Private button"
                GridPane.rowIndex="1" GridPane.columnIndex="1"/>
        <Button mnemonicParsing="false" onAction="#lambdaPrivate" text="Private lambda"
                GridPane.rowIndex="2" GridPane.columnIndex="1"/>
        <Button mnemonicParsing="false" onAction="#lambdaPublic" text="Public lambda"
                GridPane.rowIndex="3" GridPane.columnIndex="1"/>
    </children>
</fx:root>
```

The generated source code:
```java
package org.example.fxml;

import javafx.event.ActionEvent;
import javafx.event.EventHandler;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.ColumnConstraints;
import javafx.scene.layout.GridPane;
import javafx.scene.layout.Priority;
import javafx.scene.layout.RowConstraints;
import javax.annotation.processing.Generated;


@Generated(value="com.github.bsels.javafx.maven.plugin.io.FXMLSourceCodeBuilder", date="2026-01-01T12:28:58.652521641Z")
public class Dummy
        extends GridPane {


    private final bs.dummy.ActionController $internalController$;
    private final ColumnConstraints $internalVariable$000;
    private final ColumnConstraints $internalVariable$001;
    private final RowConstraints $internalVariable$002;
    private final RowConstraints $internalVariable$003;
    private final RowConstraints $internalVariable$004;
    private final Label $internalVariable$005;
    private final Label $internalVariable$006;
    private final Button $internalVariable$007;
    private final Button $internalVariable$008;
    protected final Button privateButton;
    protected final Button publicButton;
    private final java.lang.reflect.Method $reflectionMethod$0;
    private final java.lang.reflect.Method $reflectionMethod$1;

    public Dummy() {
        $internalController$ = new bs.dummy.ActionController();
        $internalVariable$000 = new ColumnConstraints();
        $internalVariable$001 = new ColumnConstraints();
        $internalVariable$002 = new RowConstraints();
        $internalVariable$003 = new RowConstraints();
        $internalVariable$004 = new RowConstraints();
        $internalVariable$005 = new Label();
        publicButton = new Button();
        $internalVariable$006 = new Label();
        privateButton = new Button();
        $internalVariable$007 = new Button();
        $internalVariable$008 = new Button();

        super();

        // Initialize reflection-based method handlers
        try {
            $reflectionMethod$0 = bs.dummy.ActionController.class.getDeclaredMethod("lambdaPrivate");
            $reflectionMethod$1 = bs.dummy.ActionController.class.getDeclaredMethod("privateMethod", javafx.event.ActionEvent.class);
        } catch (Throwable e) {
            throw new RuntimeException(e);
        }

        // End reflection-based method handlers, continue with the rest of the constructor body

        try {
            java.lang.reflect.Field field = $internalController$.getClass().getDeclaredField("privateButton");
            field.setAccessible(true);
            field.set($internalController$, privateButton);
        } catch (Throwable e) {
            throw new RuntimeException(e);
        }
        $internalController$.publicButton = publicButton;
        this.setMaxHeight(Double.NEGATIVE_INFINITY);
        this.setMaxWidth(Double.NEGATIVE_INFINITY);
        this.setMinHeight(Double.NEGATIVE_INFINITY);
        this.setMinWidth(Double.NEGATIVE_INFINITY);
        this.setPrefHeight(400.0);
        this.setPrefWidth(600.0);
        $internalVariable$000.setHgrow(Priority.SOMETIMES);
        $internalVariable$000.setMinWidth(10.0);
        $internalVariable$000.setPrefWidth(100.0);
        $internalVariable$001.setHgrow(Priority.SOMETIMES);
        $internalVariable$001.setMinWidth(10.0);
        $internalVariable$001.setPrefWidth(100.0);
        $internalVariable$002.setMinHeight(10.0);
        $internalVariable$002.setPrefHeight(30.0);
        $internalVariable$002.setVgrow(Priority.SOMETIMES);
        $internalVariable$003.setMinHeight(10.0);
        $internalVariable$003.setPrefHeight(30.0);
        $internalVariable$003.setVgrow(Priority.SOMETIMES);
        $internalVariable$004.setMinHeight(10.0);
        $internalVariable$004.setPrefHeight(30.0);
        $internalVariable$004.setVgrow(Priority.SOMETIMES);
        $internalVariable$005.setText("Public button");
        GridPane.setColumnIndex(publicButton, 1);
        publicButton.setMnemonicParsing(false);
        publicButton.setOnAction(this::publicMethod);
        publicButton.setText("Public button");
        GridPane.setRowIndex($internalVariable$006, 1);
        $internalVariable$006.setText("Private button");
        GridPane.setColumnIndex(privateButton, 1);
        GridPane.setRowIndex(privateButton, 1);
        privateButton.setMnemonicParsing(false);
        privateButton.setOnAction(this::privateMethod);
        privateButton.setText("Private button");
        GridPane.setColumnIndex($internalVariable$007, 1);
        GridPane.setRowIndex($internalVariable$007, 2);
        $internalVariable$007.setMnemonicParsing(false);
        $internalVariable$007.setOnAction(this::lambdaPrivate);
        $internalVariable$007.setText("Private lambda");
        GridPane.setColumnIndex($internalVariable$008, 1);
        GridPane.setRowIndex($internalVariable$008, 3);
        $internalVariable$008.setMnemonicParsing(false);
        $internalVariable$008.setOnAction(this::lambdaPublic);
        $internalVariable$008.setText("Public lambda");
        this.getColumnConstraints().addAll($internalVariable$000, $internalVariable$001);
        this.getRowConstraints().addAll($internalVariable$002, $internalVariable$003, $internalVariable$004);
        this.getChildren().addAll($internalVariable$005, publicButton, $internalVariable$006, privateButton, $internalVariable$007, $internalVariable$008);
        $reflectionMethod$0.setAccessible(true);
        $reflectionMethod$1.setAccessible(true);
    }

    protected void lambdaPrivate(ActionEvent param0) {
        try {
            $reflectionMethod$0.invoke($internalController$);
        } catch (Throwable e) {
            throw new RuntimeException(e);
        }
    }

    protected void lambdaPublic(ActionEvent param0) {
        $internalController$.lambdaPublic();
    }

    protected void privateMethod(ActionEvent param0) {
        try {
            $reflectionMethod$1.invoke($internalController$, param0);
        } catch (Throwable e) {
            throw new RuntimeException(e);
        }
    }

    protected void publicMethod(ActionEvent param0) {
        $internalController$.publicMethod(param0);
    }

}
```