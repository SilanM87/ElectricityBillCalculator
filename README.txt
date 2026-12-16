PRACTICAL WORK 1 - HOUSEHOLD ELECTRICITY BILL CALCULATOR
DFP50463: Java Based Application Development

FILES
-----
src/ElectricityBillCalculator.java   Complete Swing application
Practical Work 1 Report - Electricity Bill Calculator.docx   Written report

HOW TO OPEN AND RUN IN NETBEANS
-------------------------------
1. Open NetBeans IDE.
2. File > New Project > Java with Ant > Java Application > Next.
3. Project Name: ElectricityBillCalculator
   Uncheck "Create Main Class", then click Finish.
4. Right-click the project's Source Packages node > New > Java Class.
   Class Name: ElectricityBillCalculator
   Package: (leave empty), then click Finish.
5. Delete the generated class body and paste the full contents of
   src/ElectricityBillCalculator.java into the file.
6. Press F6 (Run Project). The window "Electricity Bill Calculator"
   should appear at 500 x 380.

TESTS TO SHOW
-------------
Customer Name        Usage (kWh)   Expected
Ahmad Rahman         150           RM 45.00
Ali                  200           RM 60.00
Siti Nurhaliza       250           RM 85.00
(blank)              150           Error: Please enter the customer name and electricity usage.
Ahmad                abc           Error: Electricity usage must be a number.
Ahmad                -50           Error: Electricity usage cannot be negative.
Click Clear                        Fields empty, Bill RM 0.00, Status "Waiting for calculation..."

SUBMISSION
----------
1. In NetBeans, right-click the project > Clean (optional).
2. Close NetBeans, then zip the whole ElectricityBillCalculator project
   folder (it must contain build.xml, nbproject and src).
3. Rename the zip to your name/ID if required, then upload it to CIDOS
   together with the report .docx.

