# Deploying an ASP.NET Core application on Linux

These notes outline a basic publish-and-run workflow. A real production deployment also needs an operational plan for service management, configuration, secrets, logging, health checks, TLS, updates, and rollback.

## Publish

From the project directory:

```bash
dotnet publish -c Release -o ./publish
```

The output depends on the project's target framework and publish settings. Choose framework-dependent or self-contained deployment deliberately and verify the target server has the required runtime when using a framework-dependent publish.

## Run and manage the service

For a quick local check, configure the URL and run the published application:

```bash
ASPNETCORE_URLS=http://127.0.0.1:8080 dotnet ./publish/MyApp.dll
```

For production, run the application under a service manager such as `systemd` and place it behind an appropriately configured reverse proxy. Do not expose an application directly to the public network without deciding how TLS, access controls, and network binding should work. Keep production settings (for example, `ASPNETCORE_ENVIRONMENT=Production`) and secrets outside the repository.

Process managers such as PM2 can also launch .NET applications, but they require correct environment and process configuration; avoid copying an unreviewed command into a production host.

## Updating

Prefer a repeatable deployment process that publishes a known revision, restarts the managed service, checks health, and supports rollback. Pulling arbitrary changes into a live application directory and restarting a process by numeric ID is not a reliable release strategy.

## References

- [Publish an ASP.NET Core app](https://learn.microsoft.com/aspnet/core/host-and-deploy/)
- [Configure ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/)
- [Host ASP.NET Core on Linux with Nginx](https://learn.microsoft.com/aspnet/core/host-and-deploy/linux-nginx)
