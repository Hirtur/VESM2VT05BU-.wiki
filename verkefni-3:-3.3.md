1:

1.
[tinkercad](https://www.tinkercad.com/things/khTGAgcutig-tremendous-gogo-fyyran/editel)
2:

1.
L293D er dæmigerður mótor ökumaður eða mótor bílstjóri IC sem gerir DC mótor kleift að keyra í báðar áttir. L293D er 16 pinna IC sem getur stjórnað mengi tveggja DC mótora samtímis í hvaða átt sem er. Það þýðir að þú getur stjórnað tveimur DC mótorum með einum L293D IC. Dual H-bridge Motor Driver samlaga hringrás IC.

2.
Helsti munurinn á L293 og L293D er , D í L293D gefur til kynna innvortan díóða (Output Clamp Diodes) sem þýðir að við þurfum ekki að bæta við neinum ytri íhlutum. En ef þú ert að nota L293 verður að bæta við ytri díóða. Þessi díóða er notuð við hvata skammvinna kúgun

3.

kóði

#setta hvaða pinni er hvað
int enablePin = 11;
int in1Pin = 10;
int in2Pin = 9;
int switchPin = 7;
int potPin = 0;


void setup()
{
#
  pinMode(in1Pin, OUTPUT);
  pinMode(in2Pin, OUTPUT);
  pinMode(enablePin, OUTPUT);
  pinMode(switchPin, INPUT_PULLUP);
}

void loop()
{
#Í lykkjuaðgerðinni er gildi fyrir mótorhraðann með því að deila flaumi aflestri úr pottinum með 4.
#Stuðullinn er 4 vegna þess að hliðstæður lestur verður á milli 0 og 1023 og hliðstæða framleiðsla þarf að vera á #milli 0 og 255.

  int speed = analogRead(potPin) / 4;
  boolean reverse = digitalRead(switchPin);
  setMotor(speed, reverse);                                       
}

void setMotor(int speed, boolean reverse)
{
#Ef ýtt er á hnappinn keyrir mótorinn áfram, annars keyrir hann afturábak. Gildi „öfugri“ breytu er bara stillt á #gildi sem lesið er úr rofapinnanum. Svo ef ýtt er á hnappinn, þá er þetta rangt, annars er það satt.

#Hraða- og snúningsgildin eru færð yfir í aðgerð sem kallast 'setMotor' sem mun stilla viðeigandi pinna á #ökumannflísina til að stjórna mótornum.

  analogWrite(enablePin, speed);
  digitalWrite(in1Pin, ! reverse);
  digitalWrite(in2Pin, reverse);
}


2.1

1.
Pinnar 8 og 16 eru í raun Vcc2 og Vcc1, tvö mismunandi spennuspenna á flísinni, ekki eitt framboð á hvern mótor. Vcc1 valdir inntakslöggjöf beggja para ökumanna á flísinni og Vcc2 knýr framleiðslustig beggja para ökumanna. Hvorugt sett af útgangi mótoranna mun virka nema bæði birgðir séu til staðar.

Aðskildir framboðspinnar fyrir rökfræði og úttaksstig flísar láta rökfræðihluta flísar keyra á lægri spennu en mótor drif stigi og draga úr orkunotkun. Aðskildir pinnar hjálpa einnig til við að halda hávaða frá háum straumafgangi frá því að tengjast inntakslogíkinni. Venjulega er Vcc1 (pinna 16) tengdur við 5 volta aflgjafa en Vcc2 (vélaraflsspennan) er tengdur við 12, 18 eða 24 volta aflgjafa, samsvarandi við mat á mótorunum sem ekið er.

Allir fjórir jörðupinnarnir ættu að vera tengdir saman og við jörðuhliðina (-) á báðum aflgjöfunum. Þú ættir einnig að setja framhjáþétti frá hverjum framboðsstöngunum (8 og 16) til jarðar til að draga úr hávaða sem geta komið öðrum hringrásum í uppnám og gefið frá sér EMI.

Ofangreind atriði benda á mikilvægi þess að lesa gagnablöð framleiðenda vandlega þegar þeir velja íhluti til að nota í hönnun.



3:

1.
 þu getur notað Brushed DC Motor til að bua til vibrating toothbrush.

2.
Brushless DC motor er góðir í að nota í manufacturing vegna mikils aflþéttleika, góðra snúningshraðareinkenna, mikillar afkasta, breitt hraðasviðs og lítið viðhalds

3.
þu getur notað stepper motora til að bua til tanhjól þvi stepper motor getur hreyft sig i 360 gráður með nákvæmum hreyfingum og getur still hvað hrat þu vilt hvað hann fér
