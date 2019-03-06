# Saantimääreet
Saantimääreillä (Accessibility level) vaikutetaan siihen, missä kohdassa ohjelmaa muuttujaa tai metodia voidaan käyttää.

1. Public - käyettävissä kaikkialla 
2. Protected internal - käytettävissä luokan tai perineen luokan sisällä ja samassa ohjelmassa  tai lohkossa
3. Internal - käytettävissä luokan sisällä ja sammassa ohjelmassa tai lohkossa
4. Protected - käytettävissä luokan tai perineen luokan sisällä
5. Private - käytettävissä vain luokan sisällä, oletus, jos muuta saantimäärettä ei anneta

# Kenttien suojaaminen
```c#
class Luokka
  {
  private tietotyyppi muuttuja1;
  public tietotyyppi muuttuja2
  {
    get
    {
      return muuttuja1;
    }
   set
   {
     muuttuja1 = value;
   }
 }
}
```

