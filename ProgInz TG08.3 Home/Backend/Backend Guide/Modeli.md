 Unutar ,,Data” class project-a možemo pronaći direktorij ,,Modeli”. U taj ćemo direktorij spremati klase koje će modelirati potrebne tablice u samoj bazi, te koje će se koristiti u nekim drugim dijelovima backenda, kao npr. ,,[Services](https://gumenepatkice.atlassian.net/wiki/spaces/PT/pages/5439520/Services?atl_f=content-tree)”. Uz same modele tablice, u ovom folderu nalazi se i klasa koja nasljeđuje ,,[DbContext](https://gumenepatkice.atlassian.net/wiki/spaces/PT/pages/5472272/DbContext?atl_f=content-tree)”.

Primjer klase `User`:

c#public class User
{
 [Key]
 [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
 public long IdUser { get; set; }
 
 public Guid Guid { get; set; }

 [Required]
 [StringLength(1000)]
 public string Password { get; set; }

 [Required]
 [StringLength(100)]
 public string Mail { get; set; }

 // navigational properties
 public Student? Student { get; set; }
 public Educator? Educator { get; set; }
 public Administrator? Administrator { get; set; }
 public Reviewer? Reviewer { get; set; }
} Klasa User definira tablicu Users unutar baze. Ona sadrži više propertyja koji se prevode u stupce tablice: `IdUser`, `Guid`, `Password`, `Mail`. Svaki od ovih propertyja bit će kasnije preslikan u odgovarajući stupac tablice. Tip podataka koji će se spremati u određenom stupcu određuje tip propertyja. Npr., long se preslikava u bigint.

 Propertyji Student, Educator, Administrator i Reviewer su navigacijski propertyji. Oni se ne preslikavaju u stupce tablice. Navigacijski propertyji služe za olakšavanja rada s podacima unutar [ASP.NET](http://ASP.NET) Core-a. `?` na kraju svakog tipa navigacijskog propertyja označava da vrijednost tog propertyja može biti null.

 Stvari unutar uglatih zagrada direktno iznad propertyja označavaju njegovo ograničenje ili svojstvo. Npr. `[Key]` označava primarni ključ, `[StringLength(1000)]` označava ograničenje na 1000 znakova.  


