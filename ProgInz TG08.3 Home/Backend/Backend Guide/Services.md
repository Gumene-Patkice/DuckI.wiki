 Servisi su usluge koje implementiramo za različite entitete. Servisi se nalaze u ,,Data” project-u.

 Servisi započinju pisanjem interface-a. Unutar interface-a se zapišu definicije svih metoda koje servis implementira. Nakon toga se kreira klasa za odabrani servis, te se implementira napisani interface. Jedan interface može imati više metoda.

Klasa `UserService`:

c#using Data.Models;
using Microsoft.EntityFrameworkCore;

namespace Data.Services;

public interface IUserService
{
 Task<List<User>> GetUserRolesAsync();
}

public class UserService : IUserService
{
 private readonly DataContext \_context;

 public UserService(DataContext context)
 {
 \_context = context;
 }

 public async Task<List<User>> GetUserRolesAsync()
 {
 // implementacija funkcije, ugl. fetchanje podataka iz baze
 }
}
 Dodatno, servis se mora registrirati u `program.cs`:

c#builder.Services.AddScoped<IUserService, UserService>();