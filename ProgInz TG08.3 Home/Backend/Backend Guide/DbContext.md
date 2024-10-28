 `DbContext` je jedna od najvažnijih klasa u cijelome backend dijelu projekta. `DbContext` koristi se za više stvari, primarno za povezivanje baze i za dohvat podataka ili uređivanje podataka iz baze.

 Ova klasa implementira se pomoću klase `DataContext` koja direktno nasljeđuje `DbContext`. Klasa `DataContext` može se pronaći u direktoriju ,,Modeli”, te je jedina klasa u tom direktoriju koja ne pripada entitetima.

Klasa `DataContext`:

c#public class DataContext : DbContext
{
 public DataContext(DbContextOptions options) : base(options) { }

 public DbSet<User>? Users { get; set; }
 public DbSet<Student>? Students { get; set; }
 public DbSet<Educator>? Educators { get; set; }
 public DbSet<Administrator>? Administrators { get; set; }
 public DbSet<Reviewer>? Reviewers { get; set; }

 protected override void OnModelCreating(ModelBuilder modelBuilder)
 {
 modelBuilder.ApplyConfiguration(new StudentConfiguration());
 modelBuilder.ApplyConfiguration(new UserConfiguration());
 modelBuilder.ApplyConfiguration(new EducatorConfiguration());
 modelBuilder.ApplyConfiguration(new AdministratorConfiguration());
 modelBuilder.ApplyConfiguration(new ReviewerConfiguration());

 base.OnModelCreating(modelBuilder);
 }
} Prvo imamo konstruktor `public DataContext(DbContextOptions options) : base(options) { }` koji call base konstruktor klase `DbContext`.

 Nakon toga imamo `DbSet<T>` propertyje:

c#public DbSet<User>? Users { get; set; }
public DbSet<Student>? Students { get; set; }
public DbSet<Educator>? Educators { get; set; }
public DbSet<Administrator>? Administrators { get; set; }
public DbSet<Reviewer>? Reviewers { get; set; }Za svaku tablicu koju kreiramo preko klasa entiteta u direktoriju ,,Models” moramo imati jedan `DbSet<T>` oblika iz gornjeg isječka.

 Metoda:

c#protected override void OnModelCreating(ModelBuilder modelBuilder)Služi za primjenjivanje konfiguracije koje smo spominjali u [konfiguraciji entiteta](https://gumenepatkice.atlassian.net/wiki/spaces/PT/pages/5373968/Konfiguracija+entiteta?atl_f=content-tree).

