 Direktorij ,,Configuration” može biti pronađen unutar ,,Data” class project-a. Ovdje će se nalaziti sve klase koje će ,,manualno” puniti bazu podacima. Inače će korisnik puniti bazu podacima pozivajući odgovarajuće rute.

Primjer klase `UserConfiguration`:

c#public class UserConfiguration : IEntityTypeConfiguration<User>
{
 public void Configure(EntityTypeBuilder<User> builder)
 {
 builder.HasData(
 new User { IdUser = 1, Guid = Guid.NewGuid(), Password = "password1", Mail = "user1@example.com" },
 new User { IdUser = 2, Guid = Guid.NewGuid(), Password = "password2", Mail = "user2@example.com" },
 new User { IdUser = 3, Guid = Guid.NewGuid(), Password = "password3", Mail = "user3@example.com" },
 new User { IdUser = 4, Guid = Guid.NewGuid(), Password = "password4", Mail = "user4@example.com" },
 new User { IdUser = 5, Guid = Guid.NewGuid(), Password = "password5", Mail = "user5@example.com" }
 );
 }
}
 Prvo što ovdje možemo primjetiti da klasa `UserConfiguration`nasljeđuje (implementira) sučelje `IEntityTypeConfiguration<User>`, parametrizirano s `User`. To je nešto što svaka klasa koja implementira nekakvu konfiguraciju opisanu u gornjem paragrafu mora imati. Klasa se parametrizira onim modelom entiteta u čiju tablicu ubacujemo podatke.

 Klasa implementira metodu u `public void Configure(EntityTypeBuilder<User> builder)` u kojoj definiramo instance entiteta kao npr. `new User { IdUser = 1, Guid = Guid.NewGuid(), Password = "password1", Mail = "user1@example.com" }`.

