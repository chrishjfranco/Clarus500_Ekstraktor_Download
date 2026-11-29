# Clarus500_Ekstraktor_Download
Windows utility that exports CLARUS 500 XPS reports to PDF and TXT and combines chromatographic peak areas and retention times with POMIAR temperature data. Includes the executable and user guide.

Clarus500_Ekstraktor

The program exports CLARUS reports, converts data from the POMIAR controller,
and generates two combined reports per study for peak areas and retention
times, each with the corresponding POMIAR temperatures.

WHAT YOU NEED

Use Clarus500_Ekstraktor.exe built for 64-bit Windows 10 or 11.
Double-click the file to open it.

HOW TO USE

CLARUS: Export XPS report to PDF and TXT

Select the folder containing the .xps reports. The program creates one
.pdf and one .txt file per report in the same folder. The TXT file
contains the Study field, the analysis number, and the peak data.

TEMP Controller: Convert POMIAR TXT files to DAT

Select the folder containing the raw .txt files from the POMIAR
controller. The program creates .dat files containing the analysis
number (nr.analizy) and the temperature (T.prob). Each DAT file keeps
the base name of its TXT file.

Combine CLARUS + POMIAR: Generate output TXT

Put the exported CLARUS TXT files and the corresponding POMIAR DAT
file in the same folder. Name the DAT file <Study>_pomiar.dat,
replacing <Study> with the value of the Study field in the CLARUS
TXT report. Then click the third button and select that folder.
A numbered suffix is also supported, as in <Study>_pomiar_3.dat.
The program matches the CLARUS Sample Number to the POMIAR nr.analizy
within the same study and saves both reports in the selected folder.


If you already have the exported CLARUS TXT files and the corresponding
POMIAR DAT file, you can go directly to the third button.

EXAMPLE

For a CLARUS report with Study: 3_NdCeO2_700p3, the folder can contain
these files.

3_NdCeO2_700p3.txt         CLARUS report for analysis 1
3_NdCeO2_700p3_2b(1).txt   CLARUS report for analysis 2
....			   ....
3_NdCeO2_700p3_26b.txt     CLARUS report for analysis 26
3_NdCeO2_700p3_pomiar.dat  Temperatures for the analyses

OUTPUT FILES

3_NdCeO2_700p3_output.txt
    Contains the analysis number (nr.analizy), the temperature (T.prob),
    and one peak area column per peak, in uV*sec.

3_NdCeO2_700p3_output2.txt
    Contains the analysis number (nr.analizy), the temperature (T.prob),
    and one retention time column per peak, in minutes.

Both reports start with the Study field and use tab-separated columns.
Each row corresponds to an analysis found in either input source.
A hyphen (-) indicates a missing temperature or peak value.

The program preserves existing reports. To regenerate a report, move or
rename that file before running the combination again.


-------------------------------------------------------------------------------------
Developed by Chris H J Franco as part of the SONATA 19 project “Smart Multicomponent
Catalysts for CO2 Valorization” (grant no. 2023/51/D/ST4/00339), funded by the National
Science Centre, Poland, and carried out at the Division of Nanomaterials Chemistry and
Catalysis, Institute of Low Temperature and Structure Research,
Polish Academy of Sciences, Wrocław. (2026).

