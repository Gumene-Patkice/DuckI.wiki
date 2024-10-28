 Kontroleri služe za implementaciju ruta. Unutar njih ćemo pozivati metode koje implementiramo unutar servisa, te ćemo slati http response.

 Mi ćemo kontrolere odvajati slično kao i servise, po entitetima, ali uz par iznimaka po potrebi.

Klasa `UserController`:

c#using Data.Dto;
using Data.Helpers;
using Data.Services;
using Microsoft.AspNetCore.Mvc;

namespace DuckI.Server.Controllers;

[ApiController]
[Route("api/users")]
public class UserController : ControllerBase
{
 private readonly IUserService \_userRoleService;

 public UserController(IUserService userRoleService)
 {
 \_userRoleService = userRoleService;
 }

 //[HttpGet("[action]")] <-- almost the same
 [HttpGet("displayroles")]
 public async Task<IActionResult> DisplayRoles()
 {
 var users = // pozovi funkciju servisa
 var userRoles = // koristi dto
 return Ok(userRoles); // vrati http response
 }
} Na početku se mogu primjetiti dva dekoratora, `[ApiController]` i `[Route("api/users")]`. Oni označavaju kontroler i default rutu za kontroler. Svaka metoda također mora biti dekorirana, kao npr. `[HttpGet("displayroles")]`. ,,displayroles” će ići na kraj api/users/ rute, ako se želi pozvati funkcija DisplayRoles. Dekoratori određuju rutu koja se koristi za poziv svake od funkcija.

 Svaki kontroler sadrži člana koji je referenca na objekt prikladnog servisa.

