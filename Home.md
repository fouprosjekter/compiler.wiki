# Compiler

# Oversikt

Dette prosjektet har som målsetning å inneholde parsere for kompilator for forskjellige språk samt muligens en multi-bytecode-format VM. Det meste av koden er skrevet i Java med noen få linjer C-kode for å skrive native maskinkodeinstruksjoner til minne og eksekvere disse.

## Ordforklaringer

Kompilatorer er verktøy som gjør om fra programkode (kildekode) skrevet av programmerere til noen form for binærkode som enklere og raskere kan eksekveres av prosessoreren på en datamaskin.

 - cache/hurtigminne - en prosessor på en datamaskin har et hurtigminne som anvendes til å lagre de dataene som er nylig aksessert i minne, dette er mye raskere enn vanlig minne, men er også langt mindre plass tilgjengelig i cachen. Det er derfor bra for hastighet av eksekvering å benytte denne mest mulig med å få plass til mest mulig nyttig informasjon i denne.
  - datamodell - hvordan dataene som programmet benytter under eksekvering er strukturert i minne.
  - bytekode - et format for programinstruksjoner som er lagd for å kunne interpreteres/kompileres på forskjellige prossesorarkitekturer.

## FoU-målsetninger
 - forstå bedre hvordan kompilatorer og VMer fungerer.
 - finne ut hvor rask en kompilator kan gjøres (i tid det tar å kompilere).
 - se om en kan skrive i Java en virtuell maskin for eksekvering av bytekode.

## Nytte-målsetninger
 - kunne konvertere Java til Javascript slik at kan utvikle interaktive websider i Java.
 - kunne kompilere Java-kode til eksekverbare filer slik at kan skrive systemsoftware i Java som kan kjøres uten å installere en JVM. Mye systemsoftware er per i dag skrevet i lavnivå språk som C som er langt mere utsatt for kritiske sikkerhetsproblemer og minnelekkasjer med mere, det er også mere tungvindt å utvikle/vedlikeholde. Mye av denne koden kunne like gjerne vært implementer til Java eller C# og kjørt like raskt, om ikke raskere. F.eks minne-allokering er raskere å utføre i disse enn i C/C++ (men en må i stedet tidvis rydde opp i minnet, noe som ikke er et problem for ikke-tidskritisk programvare, slik som desktopmiljøer).
  
## Målsetninger for kompilator
  - så rask som mulig parsing av kildekode.
  - støtte både parsere basert på grammatikker og parsere skrevet selv.
  - strøtte flere språk fra samme datamodell. Mange språk har mye av de samme elementene. C, C++, Java, C# og Javascript/Typescript har langt mere til felles enn de er forskjellige så her kan mye av implementasjonen gjenbrukes.
  - minimere minneallokering, kompakt datamodell i minne for å optimere cache-aksess.
  - minimere kopiering av data, kopiering av data i minne tar tid.
  - gjenbruke parser til andre formål, et utviklingsmiljø er en mulig anvendelse.
  - kunne anvendes som "transpiler", dvs konvertere fra ett høynivå språk til et annet (Java til C, Java til Javascript for å kunne utvikle nettleser klientsidekode i Java).
  - mulighet for å interpretere parse-tre direkte uten å kompilere til maskinkode. Nyttig f.eks for rask eksekvering av Javascript, mange Javascript-programmer er bare enkle snutter og det er derfor ikke verdt å gjøre optimaliseringene som moderne Javascript-motorer gjør. I stedet gjør man en noe tregere interpretering men sparer inn dette og vel så det ved at kjøringen starter mye raskere. Nyttig f.eks for websider hvor det er viktigere at en side lader raskt i starten.
  - fungere som AOT (ahead of time) kompilator for Java og andre språk som per i dag trenger en VM (virtuell maskin) for å kjøre. Dvs at en kompilerer programmet til en selvstendig kjørbar eksekverbar fil slik at en ikke behøver installere en egen VM (OpenJDK/Oracle JRE).
  - generere enkel men korrekt maskinkode for x86/AMD64 arkitektur.

## Ikke målsetning for kompilator
 - andre prosessor-arkitekturer enn x86/AMD64. Likevel er det ønskelig å tilrettelegge koden for å kunne støtte andre prosessor-arkitekturer.
 - avanserte optimaliserings-pass for prosessor arkitekturer. Dette og det over kan i stedet oppnås ved å transpilere til C og kjøre en optimaliserende C kompilator på denne.
 
## Målsetninger for virtuell maskin
  - skrevet i Java (!)
  - kompilerer til maskinkode i minne i stedet for å interpretere bytekode.
  - støtte flere bytecode-formater, f.eks Java og .net 
  
## Generelt om kompilatorer

Kompilatorer konverterer som nevnt kildekode til lavnivå maskinkode. Dette skjer som regel gjennom flere såkalte "pass" eller steg. I hovedlinjer, noe slik som dette:
  1. parsing av kildekode til et parse-tre. Dette er en hierarkisk datamodell (tre-struktur) som direkte representerer programmet men som er enklere å håndtere.
  2. resolve-pass. Kildekode er for prosjekter av noe størrelse i mange filer. Programkode i en fil kaller over i funksjonalitet implementert i andre filer. Resolve-steget finner ut av disse linkene mellom filer slik at disse kallene kan resolves.
  3. emit-pass. Genererer (emitter) maskinkode fra den parsed struktureren.
  
  For mange kompilatorer er det flere pass enn dette, de kan konvertere til et lavnivå prosessorarkitektur-uavhengig format, slik som Register Transfer Language i gcc kompilatoren. I tillegg er det gjerne flere optimaliseringspass for å ta bort kode som ikke er i bruke, inlining med mere.
  
# Design av kompilator

## Parser 

Parserer for kompilatorer kommer som regel i to varianter.
 1. generert av parser-generatorer. En parser-generator har som input en grammatikk (litt som gramatikk for vanlige språk) som beskriver strukturen i språket. Ut fra dette genereres en parser. For Java er det en gramatikk [her](https://github.com/antlr/grammars-v4/blob/master/java9/Java9.g4).
 2. "manuelt" skrevet parser, der en skriver koden selv som gjør parsing av tekst.
 
Sistnevnte er som regel mere arbeid men gir en raskere parser.
Parsere er stort sett ganske rett-frem, de leser inn kildekodefila ord for ord og gjør spesifikke kall for disse til kode implementert av programmereren, f.eks onFunctionName(String functionName).

Per i dag så er parseren basert på en grammatikk men har tenkt å skrive en selv, har skrevet parsere selv før og dette er ikke så vanskelig som en skulle tro. Har blant annet en i browserprosjektet for HTML.

### Optimaliseringer

Planlagt men ikke implementert for kompilator: For å unngå å kopiere tekst så kan alle tekststrenger holdes i minne inntil de behøvs, man kan i stedet bare behandle disse som integers (heltall) referanser (f.eks indeks inn i tekstbuffer). Mange av tekststrengene i tekstfila vil være brukt flere steder i kildekodefila slik at bare trenger lagre disse i minne ett sted.
 
## Datamodell for parse-tre

Her er det igjen (minst) et par muligheter.
 1. Allokere objekter for hver node i treet. Dette er enkelt å forholde seg til men gjør en del minneallokering.
 2. Enkode alt i heltalls-buffere, litt som bytekode men der instruksjonene tilsvarer nodene i parse-treet, eller om parse-treet var lagret til disk. Denne fører til mindre minneallokering og er mere kompakt og er derfor mere cache-vennlig.

Parse-treet er designet slik at en kan generisk iterere dette og bytte ut eller endre noder i treet. Det kan også benyttes for direkte interpretering for å eksekvere programmet som en virtuell maskin, rett etter parsing, ved å iterere over noden i parse-treet.

I browserprosjektet har jeg implementert begge modellene i parallell slik at en kan bytte mellom disse, denne metodikken vil også integreres i kompilatoren etter hvert.

## Konvertering til maskinkode

Dette er ikke påbegynt så her må det gjøres FoU.

Her lager man en lagdeling der man et generelt API som skan benyttes over flere prosessor-arkitekturer. Under der er prosessorarkitektur-spesifikke implementasjoner, så har man for hver arkitektur verktøy-moduler med API for å emitte de forskjellige maskinkodeinstruksjonene som støttes, ala `emitLoadFromMemoryToCPURegisterInstruction(memoryAddressRegister, targetRegister, addressingMode)`

Koden over vil i stor grad gjenbrukes for en VM, der man kompilerer bytekode til native maskinkodeinstruksjoner til RAM.

# Design av VM

Å lage en VM i Java høres ut som en umulig oppgve i og med at Java også eksekverer i en VM men dette bør være fullt mulig om alt Java-delen gjør er å konvertere byte-kode inn i minne og kjøre som et vanlig native-program etterhvert som det eksekverer. Dvs omtrent som en vanlig kompilator men gjøres etter behov. Dette gjøres i dag av JRockit VMen og til dels også av Oracle sin VM (Just In Time kompilering). Oracle sin VM gjør kun kompilering for ofte kjørt kode og interpreterer resten, noe som gjør den mere kompleks enn om en bare konverterte alt til maskinkode på en gang. Mulig fordel med hybridløsningen i Oracle sin VM er raskere oppstartstid (interpretere i begynnelsen) men på moderne CPUer burde en tro at denne fordelen er forsvinnende liten siden mesteparten av tiden vil være brukt til I/O (lese bytekode fra disk eller disk-cache).

## Algoritme
Algoritmen for dette er ganske enkel:

Starte med main() rutina, konvertere denne til kildekode over i native-minne. For hvert metodekall derifra så genereres en maskinkode stub for metodekall til ikke-konvertert kode som kalles derifra, denne stuben vil kalle tilbake til bytekode-til-maskinkode kompilatoren. Om denne koden påkalles så vil da koden den er stub for bli konvertert, med nye stubs for kall herifra koden på samme måte.

Lasting av bytekode skjer i egne tråder, disse vil også kunne pre-scanne koden for metodekall for å kunne forsøke pre-laste bytekode som den antar skal kjøres senere, slik at den er klar til kompilering.
 
## Optimalisering

Med grunnprinsippet over i tankene, så vil kompilatoren regenerere koden om og om igjen til den er like rask som et vanlig kompilert program, som om programmet var AOT-kompilert til en standard operativsystem-spesifikk eksekverbar fil.
Siden de fleste programmer ikke bruker 100% CPU så snart de har startet opp, betyr det at det er ledig CPU-tid til å optimalisere programmet på denne måten.
Denne regenereringen av kode skjer ved at metode-kall gjøres via en indireksjon kalt vtables. Man kaller ikke direkte til addressen maskinkoden for et metodekall er på, men i stedet slår opp minneadressen for denne i en tabell spesifikk for klassen til objektet. Dette er det samme som hva som allerede skjer ved virtuelle kall. Ved optimalisering kan en bytte ut disse mens programmet kjører. Dette kan gjøres uten å synkronisere mellom tråder eller volatile variable fordi det gjør ikke noe om en tråd kjører en ikke-optimalisert utgave av koden mens en annen kjører en nyere utgave av den, begge utgavene fungerer korrekt mtp funksjonaliteten som kjøres.

Andre optimaliseringer som i stor grad også kan gjøres for en AOT-kompilator er

 - inlining
 - eliminere virtuelle kall (kall via vtables). F.eks. om en har typene Car og Bus som begge arver fra Vehicle og har en felles metodeimplementasjon, men en finner ut at det kun er Car som benyttes i programmet som helhet så behøves det ikke virtuell dispatch. Dette skjer ganske ofte i programmer. Ofte har man laget en abstraksjon kun for å ha en test-implementasjon av en modul, men det er kun en enkelt implementasjon som benyttes i produksjon. Da er det helt unødvendig å gjøre virtuell dispatch. Denne optimaliseringen ville skje i det siste optimaliserings-passet i VMen siden man før den tid behøver vtables for alle metodekall for å kunne on-the-fly bytte ut generert kode med en annen som beskrevet tidligere.
 - objektheaderne i Java er ganske store, 16 bytes på 64bit maskiner, disse kan reduseres kraftig ned til at for et helt Integer objekt kan lagres i kun 8 bytes.
 - gjøre allokering på stack av objekter som kun brukes lokalt i metoder og ikke lagres permanent i noen andre objekter, ved å se hvor referansen evt lagres.

## Native-kall

For å kunne utføre alt dette så trenger man mot operativsystem egentlig bare implementere kall for skrive maskinkode til minne og eksekvere denne. For Linux ser dette noe slik ut som dette under. Man allokerer pages fra Linux markert som executable (pages med maskinkode som skal eksekveres må ha dette flagget satt slik at en ikke kan hoppe rett inn i andre minnedata og eksekvere disse). Deretter er det bare skrive maskinkodeinstruksjoner til disse og så gjøre et JNI kall for å hoppe til denne koden.
Dette gjør det også mulig å unit-teste modulene for maskinkode emitting fra Java.

```
JNIEXPORT jlong JNICALL Java_com_test_runtime__1native_NativeMethods_allocExecutablePages
  (JNIEnv *env, jclass cl, jint size) {

        const int pageSize = sysconf(_SC_PAGE_SIZE);

        if (pageSize == -1) {
                return -1;
        }

        void *mem;

        if (posix_memalign(&mem, pageSize, pageSize * size) < 0) {
                return -1;
        }

        if (mprotect(mem, pageSize * size, PROT_READ|PROT_WRITE|PROT_EXEC) < 0) {
                return -1;
        }


        return (long)mem;
}

JNIEXPORT void JNICALL Java_com_test_runtime__1native_NativeMethods_putBytes
  (JNIEnv *env, jclass cl, jlong dstAddress, jint dstOffset, jbyteArray srcArray, jint srcOffset, jint length) {

        jboolean isCopy;

        const jbyte *array = (*env)->GetByteArrayElements(env, srcArray, &isCopy);

        char *dst = (char *)dstAddress;

        memcpy(&dst[dstOffset], &array[srcOffset], length);
}

JNIEXPORT void JNICALL Java_com_test_runtime__1native_NativeMethods_runCode
  (JNIEnv *env, jclass cl, jlong address) {

        void *ptr = (void *)address;

        asm("call *%0" : :"r"(ptr));
}

```
