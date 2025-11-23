# How to use the FXML Generated Java Source Code?
This page explains how you can use the Java Source Code generated from the FXML files.

```fxml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.Spinner?>
<?import javafx.scene.layout.ColumnConstraints?>
<?import javafx.scene.layout.GridPane?>
<?import javafx.scene.layout.RowConstraints?>
<GridPane hgap="4.0" maxHeight="-Infinity" maxWidth="-Infinity" minHeight="-Infinity" minWidth="-Infinity"
          prefWidth="600.0" vgap="2.0" xmlns:fx="http://javafx.com/fxml/1" xmlns="http://javafx.com/javafx/17.0.12">
    <columnConstraints>
        <ColumnConstraints hgrow="NEVER"/>
        <ColumnConstraints hgrow="SOMETIMES" minWidth="10.0" prefWidth="100.0"/>
    </columnConstraints>
    <rowConstraints>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
        <RowConstraints minHeight="10.0" prefHeight="30.0" vgrow="SOMETIMES"/>
    </rowConstraints>
    <children>
        <Label text="Integer spinner:"/>
        <Label text="Double spinner:" GridPane.rowIndex="1"/>
        <Label text="Enum spinner:" GridPane.rowIndex="2"/>
        <Spinner fx:id="spinnerInteger" maxWidth="1.7976931348623157E308" GridPane.columnIndex="1">
            <!-- generic 0: java.lang.Integer -->
        </Spinner>
        <Spinner fx:id="spinnerDouble" maxWidth="1.7976931348623157E308" GridPane.columnIndex="1" GridPane.rowIndex="1">
            <!-- generic 0: java.lang.Double -->
        </Spinner>
        <Spinner fx:id="spinnerEnum" maxWidth="1.7976931348623157E308" GridPane.columnIndex="1" GridPane.rowIndex="2">
            <!-- generic 0: java.time.DayOfWeek -->
        </Spinner>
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
import javafx.geometry.Insets;
import javafx.scene.control.Label;
import javafx.scene.control.Spinner;
import javafx.scene.layout.ColumnConstraints;
import javafx.scene.layout.GridPane;
import javafx.scene.layout.Priority;
import javafx.scene.layout.RowConstraints;
import java.util.ResourceBundle;
import javax.annotation.processing.Generated;


@Generated(value="com.github.bsels.javafx.maven.plugin.io.FXMLSourceCodeBuilder", date="2025-11-23T11:07:20.687960263Z")
public abstract class Temp
    extends GridPane {
    private static final ResourceBundle RESOURCE_BUNDLE = org.example.fxml.Translations.RESOURCE_BUNDLE;

    protected final Spinner<Double> spinnerDouble;
    protected final Spinner<DayOfWeek> spinnerEnum;
    protected final Spinner<Integer> spinnerInteger;
    private final GridPane $internalVariable$000;
    private final ColumnConstraints $internalVariable$001;
    private final ColumnConstraints $internalVariable$002;
    private final RowConstraints $internalVariable$003;
    private final RowConstraints $internalVariable$004;
    private final RowConstraints $internalVariable$005;
    private final Label $internalVariable$006;
    private final Label $internalVariable$007;
    private final Label $internalVariable$008;
    private final Insets $internalVariable$009;

    protected Temp() {
        $internalVariable$000 = new GridPane();
        $internalVariable$001 = new ColumnConstraints();
        $internalVariable$002 = new ColumnConstraints();
        $internalVariable$003 = new RowConstraints();
        $internalVariable$004 = new RowConstraints();
        $internalVariable$005 = new RowConstraints();
        $internalVariable$006 = new Label();
        $internalVariable$007 = new Label();
        $internalVariable$008 = new Label();
        spinnerInteger = new Spinner<>();
        spinnerDouble = new Spinner<>();
        spinnerEnum = new Spinner<>();
        $internalVariable$009 = new Insets(8.0, 8.0, 8.0, 8.0);

        super();

        $internalVariable$000.setHgap(4.0);
        $internalVariable$000.setMaxHeight(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setMaxWidth(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setMinHeight(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setMinWidth(Double.NEGATIVE_INFINITY);
        $internalVariable$000.setPrefWidth(600.0);
        $internalVariable$000.setVgap(2.0);
        $internalVariable$001.setHgrow(Priority.NEVER);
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
        $internalVariable$006.setText("Integer spinner:");
        GridPane.setRowIndex($internalVariable$007, 1);
        $internalVariable$007.setText("Double spinner:");
        GridPane.setRowIndex($internalVariable$008, 2);
        $internalVariable$008.setText("Enum spinner:");
        GridPane.setColumnIndex(spinnerInteger, 1);
        spinnerInteger.setMaxWidth(1.7976931348623157E308);
        GridPane.setColumnIndex(spinnerDouble, 1);
        GridPane.setRowIndex(spinnerDouble, 1);
        spinnerDouble.setMaxWidth(1.7976931348623157E308);
        GridPane.setColumnIndex(spinnerEnum, 1);
        GridPane.setRowIndex(spinnerEnum, 2);
        spinnerEnum.setMaxWidth(1.7976931348623157E308);
        $internalVariable$000.getColumnConstraints().addAll($internalVariable$001, $internalVariable$002);
        $internalVariable$000.getRowConstraints().addAll($internalVariable$003, $internalVariable$004, $internalVariable$005);
        $internalVariable$000.getChildren().addAll($internalVariable$006, $internalVariable$007, $internalVariable$008, spinnerInteger, spinnerDouble, spinnerEnum);
        $internalVariable$000.setPadding($internalVariable$009);
    }
}
```

You can use the class by extending the generated source code.
```java
package org.example.fxml.usage;

import javafx.collections.FXCollections;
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
}
```