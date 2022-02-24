<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">
<title>Dynamic VAT Management</title>
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Helvetica;
	panose-1:2 11 6 4 2 2 2 2 2 4;}
@font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;}
@font-face
	{font-family:SimSun;
	panose-1:2 1 6 0 3 1 1 1 1 1;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;}
@font-face
	{font-family:"Segoe UI";
	panose-1:2 11 5 2 4 2 4 2 2 3;}
@font-face
	{font-family:Consolas;
	panose-1:2 11 6 9 2 2 4 3 2 4;}
@font-face
	{font-family:"\@SimSun";
	panose-1:2 1 6 0 3 1 1 1 1 1;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
h1
	{mso-style-link:"Overskrift 1 Tegn";
	margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:2.0pt;
	margin-left:3.6pt;
	page-break-before:always;
	page-break-after:avoid;
	font-size:14.0pt;
	font-family:"Calibri",sans-serif;
	color:#6E6E6E;
	text-transform:uppercase;
	font-weight:normal;}
h2
	{mso-style-link:"Overskrift 2 Tegn";
	margin-top:18.0pt;
	margin-right:3.6pt;
	margin-bottom:6.0pt;
	margin-left:3.6pt;
	page-break-after:avoid;
	border:none;
	padding:0cm;
	font-size:12.0pt;
	font-family:"Calibri",sans-serif;
	color:#858585;
	text-transform:uppercase;
	letter-spacing:1.0pt;}
h3
	{mso-style-link:"Overskrift 3 Tegn";
	margin-top:12.0pt;
	margin-right:3.6pt;
	margin-bottom:6.0pt;
	margin-left:3.6pt;
	page-break-after:avoid;
	font-size:12.0pt;
	font-family:"Calibri",sans-serif;
	color:#4B4B4B;
	text-transform:uppercase;}
h4
	{mso-style-link:"Overskrift 4 Tegn";
	margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	font-weight:normal;}
p.MsoToc1, li.MsoToc1, div.MsoToc1
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:5.0pt;
	margin-left:0cm;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoToc2, li.MsoToc2, div.MsoToc2
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:5.0pt;
	margin-left:11.0pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoToc3, li.MsoToc3, div.MsoToc3
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:5.0pt;
	margin-left:22.0pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoCaption, li.MsoCaption, div.MsoCaption
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	font-variant:small-caps;
	color:#595959;
	font-weight:bold;}
p.MsoTitle, li.MsoTitle, div.MsoTitle
	{mso-style-link:"Titel Tegn";
	margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	text-align:right;
	font-size:26.0pt;
	font-family:"Calibri",sans-serif;
	color:#858585;
	text-transform:uppercase;}
p.MsoSubtitle, li.MsoSubtitle, div.MsoSubtitle
	{mso-style-link:"Undertitel Tegn";
	margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	text-align:right;
	font-size:14.0pt;
	font-family:"Calibri",sans-serif;
	text-transform:uppercase;}
a:link, span.MsoHyperlink
	{color:#404040;
	text-decoration:underline;}
p.MsoListParagraph, li.MsoListParagraph, div.MsoListParagraph
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:36.0pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpFirst, li.MsoListParagraphCxSpFirst, div.MsoListParagraphCxSpFirst
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:36.0pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpMiddle, li.MsoListParagraphCxSpMiddle, div.MsoListParagraphCxSpMiddle
	{margin-top:0cm;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:36.0pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpLast, li.MsoListParagraphCxSpLast, div.MsoListParagraphCxSpLast
	{margin-top:0cm;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:36.0pt;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoTocHeading, li.MsoTocHeading, div.MsoTocHeading
	{margin-top:6.0pt;
	margin-right:3.6pt;
	margin-bottom:2.0pt;
	margin-left:3.6pt;
	page-break-before:always;
	page-break-after:avoid;
	font-size:14.0pt;
	font-family:"Calibri",sans-serif;
	color:#6E6E6E;
	text-transform:uppercase;}
span.Overskrift1Tegn
	{mso-style-name:"Overskrift 1 Tegn";
	mso-style-link:"Overskrift 1";
	font-family:"Calibri",sans-serif;
	color:#6E6E6E;
	text-transform:uppercase;}
span.Overskrift2Tegn
	{mso-style-name:"Overskrift 2 Tegn";
	mso-style-link:"Overskrift 2";
	font-family:"Calibri",sans-serif;
	color:#858585;
	text-transform:uppercase;
	letter-spacing:1.0pt;
	font-weight:bold;}
span.Overskrift3Tegn
	{mso-style-name:"Overskrift 3 Tegn";
	mso-style-link:"Overskrift 3";
	font-family:"Calibri",sans-serif;
	color:#4B4B4B;
	text-transform:uppercase;
	font-weight:bold;}
span.Overskrift4Tegn
	{mso-style-name:"Overskrift 4 Tegn";
	mso-style-link:"Overskrift 4";
	font-family:"Calibri",sans-serif;}
span.TitelTegn
	{mso-style-name:"Titel Tegn";
	mso-style-link:Titel;
	font-family:"Calibri",sans-serif;
	color:#858585;
	text-transform:uppercase;}
span.UndertitelTegn
	{mso-style-name:"Undertitel Tegn";
	mso-style-link:Undertitel;
	font-family:"Calibri",sans-serif;
	text-transform:uppercase;}
p.Kontaktoplysninger, li.Kontaktoplysninger, div.Kontaktoplysninger
	{mso-style-name:Kontaktoplysninger;
	margin-top:84.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	text-align:right;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	text-transform:uppercase;}
p.KontaktoplysningerCxSpFirst, li.KontaktoplysningerCxSpFirst, div.KontaktoplysningerCxSpFirst
	{mso-style-name:KontaktoplysningerCxSpFirst;
	margin-top:84.0pt;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	text-align:right;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	text-transform:uppercase;}
p.KontaktoplysningerCxSpMiddle, li.KontaktoplysningerCxSpMiddle, div.KontaktoplysningerCxSpMiddle
	{mso-style-name:KontaktoplysningerCxSpMiddle;
	margin-top:0cm;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	text-align:right;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	text-transform:uppercase;}
p.KontaktoplysningerCxSpLast, li.KontaktoplysningerCxSpLast, div.KontaktoplysningerCxSpLast
	{mso-style-name:KontaktoplysningerCxSpLast;
	margin-top:0cm;
	margin-right:3.6pt;
	margin-bottom:0cm;
	margin-left:3.6pt;
	text-align:right;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	text-transform:uppercase;}
span.resolvedvariable
	{mso-style-name:resolvedvariable;}
.MsoChpDefault
	{font-family:"Calibri",sans-serif;}
.MsoPapDefault
	{margin-bottom:12.0pt;
	line-height:105%;}
 /* Page Definitions */
 @page WordSection1
	{size:595.3pt 841.9pt;
	margin:72.0pt 72.0pt 72.0pt 72.0pt;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>

</head>

<body lang=DA link="#404040" vlink="#919191" style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoSubtitle align=left style='text-align:left'>DVM ver. ï¿½1.1.0.6</p>

<p class=MsoSubtitle align=left style='text-align:left'>Retail-ITS: 17.08.21</p>

<p class=MsoTitle align=left style='text-align:left'>Dynamic VAT Management</p>

<p class=MsoSubtitle align=left style='text-align:left'>Dokumentets undertitel</p>

<p class=KontaktoplysningerCxSpFirst align=left style='text-align:left'>Af Henrik
Aalund Olsen</p>

<p class=KontaktoplysningerCxSpLast align=left style='text-align:left'><i><span
lang=EN-US>Reatail-ITS</span></i></p>

<span lang=EN-US style='font-size:11.0pt;line-height:105%;font-family:"Calibri",sans-serif'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:12.0pt;
margin-left:0cm;line-height:105%'><span lang=EN-US style='text-transform:uppercase'>&nbsp;</span></p>

<p class=Kontaktoplysninger><span lang=EN-US>&nbsp;</span></p>

<h1><a name="_Toc61479828"></a><span lang=EN-US>Dynamic VAT Management</span></h1>

<p class=MsoNormal>Dynamic VAT Management er udviklet til at skifte moms, pï¿½
udenrigstrafik, afhï¿½ngig af destination. </p>

<p class=MsoNormal>Modulet skifter moms, ved at ï¿½ndre POS transaktionernes <i>VAT
Bus. Posting Group</i>, ved opslag i <i>Timetable</i>, som skal indlï¿½ses i
systemet, for at moms-skiftet kan udfï¿½res.</p>

<p class=MsoNormal>Uden <i>Timetable</i>, vil systemet anvender den, pï¿½ <i>Store
Card</i> angivne <i>VAT Bud. Posting Group</i>.</p>

<p class=MsoNormal>Modulet Giver ikke umiddelbart mulighed for ï¿½ndring af
dimensioner eller andre parametre, som ikke er styret af <i>Moms
bogfï¿½ringsgruppen</i>.</p>

<p class=MsoNormal>Modulet er udviklet pï¿½ engelsk og dansk oversï¿½ttelse er pt.
ikke tilgï¿½ngelig.</p>

<p class=MsoNormal><b><i>Ingen behov for Opgave-kï¿½ til opdatering af moms.</i></b></p>

<b><i><span style='font-size:11.0pt;line-height:105%;font-family:"Calibri",sans-serif'><br
clear=all style='page-break-before:always'>
</span></i></b>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:12.0pt;
margin-left:0cm;line-height:105%'><b><i>&nbsp;</i></b></p>

<p class=MsoTocHeading>Indhold</p>

<p class=MsoToc1><a href="#_Toc61479828"><span lang=EN-US>Dynamic VAT
Management</span><span style='color:windowtext;display:none;text-decoration:
none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>2</span></a></p>

<p class=MsoToc2><a href="#_Toc61479829">Vessel Setup<span style='color:windowtext;
display:none;text-decoration:none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>4</span></a></p>

<p class=MsoToc2><a href="#_Toc61479830">Timetable<span style='color:windowtext;
display:none;text-decoration:none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>5</span></a></p>

<p class=MsoToc3><a href="#_Toc61479831"><span lang=NO-BOK>Manuel Timetable
import</span><span style='color:windowtext;display:none;text-decoration:none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>5</span></a></p>

<p class=MsoToc3><a href="#_Toc61479832">Maskinel Timetable import<span
style='color:windowtext;display:none;text-decoration:none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>5</span></a></p>

<p class=MsoToc3><a href="#_Toc61479833">POS Tags<span style='color:windowtext;
display:none;text-decoration:none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>13</span></a></p>

<p class=MsoToc2><a href="#_Toc61479834">POS TAGS oversigt<span
style='color:windowtext;display:none;text-decoration:none'>. </span><span
style='color:windowtext;display:none;text-decoration:none'>13</span></a></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b><i>&nbsp;</i></b></p>

<p class=MsoNormal style='margin-left:0cm'>&nbsp;</p>

<b><span style='font-size:12.0pt;font-family:"Calibri",sans-serif;color:#858585;
text-transform:uppercase;letter-spacing:1.0pt'><br clear=all style='page-break-before:
always'>
</span></b>

<div style='border:none;border-top:solid #858585 1.0pt;padding:1.0pt 0cm 0cm 0cm;
margin-left:3.6pt;margin-right:3.6pt'>

<h2 style='margin-top:18.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm'><a name="_Toc61479829">Vessel Setup</a></h2>

</div>

<p class=MsoNormal><img width=601 height=163 id="Billede 14"
src="dvm/image001.jpg"></p>

<p class=MsoNormal>Fï¿½r <i>Dynamic VAT Management</i> kan tages i brug, skal der
oprettes <i>Vessels</i> og <i>Routes</i> og <i>Legs</i>.</p>

<p class=MsoNormal>Alle ruter oprettes i tabellen Route. Bemï¿½rk at alle ruter,
der forefindes i <i>Timetable</i> filen, skal vï¿½re oprettet. I modsat fald, vil
<i>Timetable</i> indlï¿½sningen fejle.</p>

<p class=MsoNormal><img width=602 height=348 id="Billede 26"
src="dvm/image002.jpg"></p>

<p class=MsoNormal>For alle ruter, oprettes <i>Legs</i>, som finde i menueï¿½en.</p>

<p class=MsoNormal><img width=410 height=88 id="Billede 29"
src="dvm/image003.jpg"></p>

<p class=MsoNormal>Nï¿½r opsï¿½tningen er pï¿½ plads, skal Curent Vessel vï¿½lges. </p>

<p class=MsoNormal>Current Vessel, anvendes af POSï¿½en, til bestemmelse af Moms
bogfï¿½ringsgruppe.</p>

<p class=MsoNormal>&nbsp;</p>

<div style='border:solid windowtext 1.0pt;padding:1.0pt 4.0pt 1.0pt 4.0pt;
margin-left:3.6pt;margin-right:3.6pt'>

<p class=MsoNormal style='margin-top:6.0pt;margin-right:0cm;margin-bottom:0cm;
margin-left:0cm;margin-bottom:.0001pt;border:none;padding:0cm'><b>Bemï¿½rk!</b> <span
lang=NO-BOK>Dynamisk Momskode er kun aktiveret, hvis <i>DVM Enable</i> er
markeret.</span></p>

</div>

<p class=MsoNormal><span lang=NO-BOK>&nbsp;</span></p>

<p class=MsoNormal><img width=602 height=41 id="Billede 22"
src="dvm/image004.jpg"></p>

<p class=MsoNormal>Pï¿½ Vessel Setup siden,ï¿½ er der i yderligere adgang til
manuel indlï¿½sning (se afsnittet Manuel Timetable import).</p>

<p class=MsoNormal>Funktionen <i>Actual VAT Code</i> viser den aktuelle Bus.
VAT Code.</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:12.0pt;
margin-left:0cm;line-height:105%'><b>&nbsp;</b></p>

<div style='border:none;border-top:solid #858585 1.0pt;padding:1.0pt 0cm 0cm 0cm;
margin-left:3.6pt;margin-right:3.6pt'>

<h2 style='margin-top:18.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm'><a name="_Toc61479830">Timetable</a></h2>

</div>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Timetable indeholder oplysninger om Route, Leg, afgang og
ankomst.</p>

<p class=MsoNormal>Ud fra Shift Date Time, afgï¿½res tidspunktet, for afgang moms
skiftet.</p>

<p class=MsoNormal><img width=602 height=365 id="Billede 6"
src="dvm/image005.png"></p>

<h3><a name="_Toc61479831"><span lang=NO-BOK>Manuel Timetable import</span></a></h3>

<p class=MsoNormal>Fra <i>Vessel Setup</i>, kan der via menupunktet <i>Import
Timetable</i>, indlï¿½ses fra valgfri fil-placering.</p>

<p class=MsoNormal><img width=601 height=158 id="Billede 15"
src="dvm/image006.jpg"></p>

<p class=MsoListParagraph style='margin-left:39.6pt;text-indent:-18.0pt'><span
lang=EN-US style='font-family:Symbol'>ï¿½<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>Import Timetable (Create)<br>
this is used to create timetables</span></p>

<h3><a name="_Toc61479832">Maskinel Timetable import</a></h3>

<p class=MsoNormal>Indlï¿½sning af Timetables, sker via et api, hvor Timetables
uploades i xml-fprmat.</p>

<p class=MsoNormal>Der findes 2 apiï¿½er til indlï¿½sning af <i>timetable</i>:</p>

<p class=MsoListParagraphCxSpFirst style='margin-left:39.6pt;text-indent:-18.0pt'><a
name="_Hlk80133409">1.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span><span style='color:#0070C0'>fileTimetables</span></a>: indlï¿½sning af nye
sejlpalaner</p>

<p class=MsoListParagraphCxSpLast style='margin-left:39.6pt;text-indent:-18.0pt'>2.<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span><span
style='color:#0070C0'>fileTimetablesChanges</span>: indlï¿½sning af
opdatering/rettelser til eksisterende timeplaner.</p>

<p class=MsoNormal>Indlï¿½stningen foregï¿½r i tre trin:</p>

<p class=MsoNormal><span lang=EN-US>For at uploade Timetable</span></p>

<p class=MsoListParagraphCxSpFirst style='margin-left:21.6pt;text-indent:-18.0pt'><span
lang=EN-US>1.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>Create File Id</span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:21.6pt;text-indent:-18.0pt'><span
lang=EN-US>2.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>Upload Xml-file</span></p>

<p class=MsoListParagraphCxSpLast style='margin-left:21.6pt;text-indent:-18.0pt'><span
lang=EN-US>3.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>Import Data</span></p>

<p class=MsoNormal>LSCentral konsulenten skal levere fï¿½lgende vï¿½rdier:</p>

<p class=MsoListParagraphCxSpFirst style='margin-left:25.2pt;text-indent:-18.0pt'><span
lang=EN-US>1.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>API Key</span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:25.2pt;text-indent:-18.0pt'>2.<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span>{{url}}
ï¿½ basis url, til LSCENTRAL</p>

<p class=MsoListParagraphCxSpLast style='margin-left:25.2pt;text-indent:-18.0pt'><span
lang=EN-US>3.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span lang=EN-US>{{companyId}} - DBC/LSCENTRAL Company ID</span></p>

<p class=MsoNormal><i>Bemï¿½rk I kodeeksempler, er skal {{ï¿½}} erstattes af den
tilhï¿½rende vï¿½rdi.</i></p>

<p class=MsoNormal>&nbsp;</p>

<h4>Create File Id</h4>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span class=resolvedvariable><span style='font-size:9.0pt;
font-family:"Helvetica",sans-serif;color:black;background:white'>For at indlï¿½se
en Timetable fil, skal der fï¿½rst oprettes et Id. Dette gï¿½res med nedenstï¿½ende
api-kald:</span></span></p>

<p class=MsoNormal style='margin:0cm;margin-bottom:.0001pt;line-height:13.5pt;
background:#FFFFFE'><span class=resolvedvariable><span style='font-size:9.0pt;
font-family:"Helvetica",sans-serif;background:lightgrey'>&nbsp;</span></span></p>

<p class=MsoNormal style='margin:0cm;margin-bottom:.0001pt;line-height:13.5pt;
background:#FFFFFE'><span class=resolvedvariable><i><span lang=EN-US
style='font-size:9.0pt;font-family:"Helvetica",sans-serif;color:black;
background:lightgrey'>{{url}}</span></i></span><i><span lang=EN-US
style='font-size:9.0pt;font-family:"Helvetica",sans-serif;color:#505050;
background:lightgrey'>/api/vessel/dvm/v1.0/companies(</span></i><span
class=resolvedvariable><i><span lang=EN-US style='font-size:9.0pt;font-family:
"Helvetica",sans-serif;color:black;background:lightgrey'>{{companyId}}</span></i></span><i><span
lang=EN-US style='font-size:9.0pt;font-family:"Helvetica",sans-serif;
color:#505050;background:lightgrey'>)/fileTimetables/?tenant=Default</span></i></p>

<p class=MsoNormal style='margin:0cm;margin-bottom:.0001pt;line-height:13.5pt;
background:#FFFFFE'><span lang=EN-US style='font-size:9.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin:0cm;margin-bottom:.0001pt;line-height:13.5pt;
background:#FFFFFE'><i><span style='font-size:9.0pt;font-family:Consolas;
color:black'>{{url}} og {{companyId}} oplyses af LSCentral konsulenten.</span></i></p>

<p class=MsoNormal style='margin:0cm;margin-bottom:.0001pt;line-height:13.5pt;
background:#FFFFFE'><i><span style='font-size:9.0pt;font-family:Consolas;
color:black'>Det samme gï¿½lder for tenant, hvis dette ikke er Default, eller
hvis tenant ikke skal angives.</span></i></p>

<p class=MsoNormal><span class=resolvedvariable><span style='font-size:9.0pt;
font-family:"Helvetica",sans-serif;color:black;background:white'>Herunder ses
eksempler pï¿½ api-kald.</span></span></p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=207 src="dvm/image007.png"
alt="curl --location --request POST 'http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies({{companyId}})/fileTimetables/?tenant=Default' \&#13;&#10;--header 'Authorization: Basic YWRtaW46UzBtZVBAc3N3MHJk' \&#13;&#10;--header 'Content-Type: application/json' \&#13;&#10;--data-raw '{&#13;&#10;    &quot;name&quot;:&quot;Timetable File&quot;&#13;&#10;}'&#13;&#10;&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 1 Curl Api kald</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=278 src="dvm/image008.png"
alt="var client = new RestClient(&quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies(companyId)/fileTimetables/?tenant=Default&quot;);&#13;&#10;client.Timeout = -1;&#13;&#10;var request = new RestRequest(Method.POST);&#13;&#10;request.AddHeader(&quot;Authorization&quot;, &quot;Basic YWRtaW46UzBtZVBAc3N3MHJk&quot;);&#13;&#10;request.AddHeader(&quot;Content-Type&quot;, &quot;application/json&quot;);&#13;&#10;request.AddParameter(&quot;application/json&quot;, &quot;{\r\n    \&quot;name\&quot;:\&quot;Timetable File\&quot;\r\n}&quot;,  ParameterType.RequestBody);&#13;&#10;IRestResponse response = client.Execute(request);&#13;&#10;Console.WriteLine(response.Content);&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 2 C# API kald</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Efter sucessfyldt oprettelse, modtages nedenstï¿½ende
response, hvor feltet iD, indeholder det Fil Id, der skal anvendes i
efterfï¿½lgende kald.</p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=278 src="dvm/image009.png"
alt="{&#13;&#10;    &quot;@odata.context&quot;: &quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/$metadata#companies(46ef8c94-0339-eb11-bb53-000d3a231313)/fileTimetables/$entity&quot;,&#13;&#10;    &quot;@odata.etag&quot;: &quot;W/\&quot;JzQ0O1lRbVUwQVo0cFJMNDRWSzM4R0FoaGdObStnWHVrcXNmTFpvWlpQMkpIR0k9MTswMDsn\&quot;&quot;,&#13;&#10;    &quot;iD&quot;: 831581,&#13;&#10;    &quot;data@odata.mediaEditLink&quot;: &quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies(46ef8c94-0339-eb11-bb53-000d3a231313)/fileTimetables(831581)/data&quot;,&#13;&#10;    &quot;data@odata.mediaReadLink&quot;: &quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies(46ef8c94-0339-eb11-bb53-000d3a231313)/fileTimetables(831581)/data&quot;,&#13;&#10;    &quot;name&quot;: &quot;Timetable File&quot;,&#13;&#10;    &quot;value&quot;: &quot;&quot;&#13;&#10;}&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 3 Response fra api. iD'et skal avendes i
efterfï¿½lgende kald.</p>

<p class=MsoNormal>&nbsp;</p>

<h4>Upload File </h4>

<p class=MsoNormal>Upload sker med nedenstï¿½ende api-kald, hvor iD erstattes med
iD, fra foregï¿½ende response.</p>

<p class=MsoNormal><span class=resolvedvariable><span style='font-size:9.0pt;
font-family:"Helvetica",sans-serif;color:black;background:lightgrey'>{{url}}</span></span><span
style='font-size:9.0pt;font-family:"Helvetica",sans-serif;color:#505050;
background:lightgrey'>/api/vessel/dvm/v1.0/companies(</span><span
class=resolvedvariable><span style='font-size:9.0pt;font-family:"Helvetica",sans-serif;
color:black;background:lightgrey'>{{companyId}}</span></span><span
style='font-size:9.0pt;font-family:"Helvetica",sans-serif;color:#505050;
background:lightgrey'>)/fileTimetables(</span><span style='font-size:9.0pt;
font-family:"Helvetica",sans-serif;color:#505050;background:yellow'>{{<b>iD</b>}}</span><span
style='font-size:9.0pt;font-family:"Helvetica",sans-serif;color:#505050;
background:lightgrey'>)/data?tenant=Default</span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='margin-left:0cm;page-break-after:avoid'><span
lang=EN-US><img width=601 height=207
src="dvm/image010.png"
alt="curl --location --request PATCH 'http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies({{companyId}})/fileTimetables({{iD}})/data?tenant=Default' \&#13;&#10;--header 'Authorization: Basic YWRtaW46UzBtZVBAc3N3MHJk' \&#13;&#10;--header 'If-Match: *' \&#13;&#10;--header 'Content-Type: application/xml' \&#13;&#10;--data-binary '@/C:/Users/henri/Downloads/timetablecreate20201218_001500.xml'&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 4 CURL API kald</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=342 src="dvm/image011.png"
alt="var client = new RestClient(&quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies({{companyId}})/fileTimetables({{id}})/data?tenant=Default&quot;);&#13;&#10;client.Timeout = -1;&#13;&#10;var request = new RestRequest(Method.PATCH);&#13;&#10;request.AddHeader(&quot;Authorization&quot;, &quot;Basic YWRtaW46UzBtZVBAc3N3MHJk&quot;);&#13;&#10;request.AddHeader(&quot;If-Match&quot;, &quot;*&quot;);&#13;&#10;request.AddHeader(&quot;Content-Type&quot;, &quot;application/xml&quot;);&#13;&#10;request.AddParameter(&quot;application/xml&quot;, &quot;&lt;file contents here&gt;&quot;, ParameterType.RequestBody);&#13;&#10;IRestResponse response = client.Execute(request);&#13;&#10;Console.WriteLine(response.Content);&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 5 C# API kald</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<h4>Xml Fileformat </h4>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Det er muligt at indlï¿½se Timetables, fra Xml-fil, der
overholder fï¿½lgende nedenstï¿½ende formater.</p>

<p class=MsoNormal>Bemï¿½rk at der er et format, for hver af de to
timetables-apiï¿½er (som er i overensstemmelse med de formater, der har vï¿½ret anvendt
til NAVISION).</p>

<p class=MsoCaption style='page-break-after:avoid'>Figure 1FILFORMAT
FOR TIMETABLES</p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=NO-BOK><img
width=428 height=607 id="Billede 10"
src="dvm/image012.png"></span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoCaption style='page-break-after:avoid'>Figure 2Filformat
for <i>timetablesChanges</i></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:12.0pt;
margin-left:0cm;line-height:105%'><img width=410 height=220 id="Billede 23"
src="dvm/image013.jpg"><br clear=all style='page-break-before:
always'>
</p>

<p class=MsoNormal>&nbsp;</p>

<span lang=NO-BOK style='font-size:11.0pt;line-height:105%;font-family:"Calibri",sans-serif'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:12.0pt;
margin-left:0cm;line-height:105%'><b><span lang=NO-BOK style='font-size:12.0pt;
line-height:105%;color:#4B4B4B;text-transform:uppercase'>&nbsp;</span></b></p>

<p class=MsoNormal style='margin-left:0cm'><span lang=EN-US>&nbsp;</span></p>

<h4><span lang=EN-US>Import Data</span></h4>

<p class=MsoNormal><span class=resolvedvariable><span lang=EN-US
style='font-size:9.0pt;font-family:"Helvetica",sans-serif;color:black;
background:white'>{{url}}</span></span><span lang=EN-US style='font-size:9.0pt;
font-family:"Helvetica",sans-serif;color:#505050;background:white'>/api/vessel/dvm/v1.0/companies(</span><span
class=resolvedvariable><span lang=EN-US style='font-size:9.0pt;font-family:
"Helvetica",sans-serif;color:black;background:white'>{{companyId}}</span></span><span
lang=EN-US style='font-size:9.0pt;font-family:"Helvetica",sans-serif;
color:#505050;background:white'>)/fileTimetables({id})/Microsoft.NAV.importData?tenant=Default</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=167 src="dvm/image014.png"
alt="curl --location --request POST 'http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies(46ef8c94-0339-eb11-bb53-000d3a231313)/fileTimetables(831584)/Microsoft.NAV.importData?tenant=Default' \&#13;&#10;--header 'Authorization: Basic YWRtaW46UzBtZVBAc3N3MHJk'&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 6 CURL API KALD</p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=342 src="dvm/image015.png"
alt="var client = new RestClient(&quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/companies(46ef8c94-0339-eb11-bb53-000d3a231313)/fileTimetables(831584)/Microsoft.NAV.importData?tenant=Default&quot;);&#13;&#10;client.Timeout = -1;&#13;&#10;var request = new RestRequest(Method.POST);&#13;&#10;request.AddHeader(&quot;Authorization&quot;, &quot;Basic YWRtaW46UzBtZVBAc3N3MHJk&quot;);&#13;&#10;IRestResponse response = client.Execute(request);&#13;&#10;Console.WriteLine(response.Content);&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 7 C# API kald</p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=168 src="dvm/image016.png"
alt="{&#13;&#10;    &quot;@odata.context&quot;: &quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/$metadata#Edm.String&quot;,&#13;&#10;    &quot;value&quot;: &quot;No data - please upload file.&quot;&#13;&#10;}&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 8 Response, hvis der ikke er uploaded data.</p>

<p class=MsoNormal><span lang=EN-US>&nbsp;</span></p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=168 src="dvm/image017.png"
alt="{&#13;&#10;    &quot;@odata.context&quot;: &quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/$metadata#Edm.String&quot;,&#13;&#10;    &quot;value&quot;: &quot;OK&quot;&#13;&#10;}&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 94 Response, hvis indlï¿½sningen er gï¿½et godt</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Der kan forekomme andre fejlmeddelelser, hvis de uploadede
data ikke kan valideres.</p>

<p class=MsoNormal>Her ses eksempel pï¿½ fejl, hvis en allerede indlï¿½st timetable
forsï¿½ges indlï¿½st.</p>

<p class=MsoNormal style='page-break-after:avoid'><span lang=EN-US><img
width=601 height=168 src="dvm/image018.png"
alt="{&#13;&#10;    &quot;@odata.context&quot;: &quot;http://lscentraldemo:7048/BC/api/vessel/dvm/v1.0/$metadata#Edm.String&quot;,&#13;&#10;    &quot;value&quot;: &quot;The record in table Timetable already exists. Identification fields and values: Timetable No='422766'&quot;&#13;&#10;}&#13;&#10;"></span></p>

<p class=MsoCaption>Eksempel 10 EKSEMPEL Pï¿½ FEJL VED INDLï¿½SNING AF DATA</p>

<span style='font-size:11.0pt;line-height:105%;font-family:"Calibri",sans-serif'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:12.0pt;
margin-left:0cm;line-height:105%'>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<div style='border:none;border-top:solid #858585 1.0pt;padding:1.0pt 0cm 0cm 0cm;
margin-left:3.6pt;margin-right:3.6pt'>

<h2 style='margin-top:18.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm'><a name="_Toc61479833">POS Tags</a></h2>

</div>

<p class=MsoNormal>Ved installation/upgrade af Dynamic VAT Management
installeres fï¿½lgende POS Tags:</p>

<h3><a name="_Toc61479834">POS TAGS oversigt</a></h3>

<table class=MsoTable15Grid1LightAccent2 border=1 cellspacing=0 cellpadding=0
 summary="Oversigt over plan" width="100%" style='width:100.0%;border-collapse:
 collapse;border:none'>
 <thead>
  <tr>
   <td width=164 valign=bottom style='width:123.25pt;border-top:none;
   border-left:none;border-bottom:solid #D0D0D0 1.5pt;border-right:solid #E0E0E0 1.0pt;
   padding:0cm 0cm 0cm 0cm'>
   <p class=MsoNormal><b>ï¿½velse:</b></p>
   </td>
   <td width=460 valign=bottom style='width:344.75pt;border:none;border-bottom:
   solid #D0D0D0 1.5pt;padding:0cm 0cm 0cm 0cm'>
   <p class=MsoNormal><b>Navn</b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td width=164 valign=top style='width:123.25pt;border-top:none;border-left:
  none;border-bottom:solid #E0E0E0 1.0pt;border-right:solid #E0E0E0 1.0pt;
  padding:0cm 0cm 0cm 0cm'>
  <p class=MsoNormal><b>VAT_BUS_POST_GRP:</b></p>
  </td>
  <td width=460 valign=top style='width:344.75pt;border:none;border-bottom:
  solid #E0E0E0 1.0pt;padding:0cm 0cm 0cm 0cm'>
  <p class=MsoNormal>Returnere transaktionens aktuelle <i>Moms bogfï¿½ringsgruppe</i>.
  Gï¿½r de muligt at se at transaktionen gennemfï¿½res med den korrekte moms.</p>
  </td>
 </tr>
 <tr>
  <td width=164 valign=top style='width:123.25pt;border-top:none;border-left:
  none;border-bottom:solid #E0E0E0 1.0pt;border-right:solid #E0E0E0 1.0pt;
  padding:0cm 0cm 0cm 0cm'>
  <p class=MsoNormal><b>&nbsp;</b></p>
  </td>
  <td width=460 valign=top style='width:344.75pt;border:none;border-bottom:
  solid #E0E0E0 1.0pt;padding:0cm 0cm 0cm 0cm'>
  <p class=MsoNormal>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td width=164 valign=top style='width:123.25pt;border-top:none;border-left:
  none;border-bottom:solid #E0E0E0 1.0pt;border-right:solid #E0E0E0 1.0pt;
  padding:0cm 0cm 0cm 0cm'>
  <p class=MsoNormal><b>&nbsp;</b></p>
  </td>
  <td width=460 valign=top style='width:344.75pt;border:none;border-bottom:
  solid #E0E0E0 1.0pt;padding:0cm 0cm 0cm 0cm'>
  <p class=MsoNormal>&nbsp;</p>
  </td>
 </tr>
</table>

<div style='border:none;border-top:solid #858585 1.0pt;padding:1.0pt 0cm 0cm 0cm;
margin-left:0cm;margin-right:3.6pt'>

<h2 style='margin-top:18.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm'>&nbsp;</h2>

</div>

<p class=MsoNormal><img width=602 height=361 id="Billede 4"
src="dvm/image019.png"></p>

</div>

</body>

</html>
