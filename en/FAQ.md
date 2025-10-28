English | [中文](../zh/FAQ)

# FAQ

## Service fails to start?
- Check if the port is occupied and change the port

## API not mocked?
- Ensure the path matches exactly and the mock row is enabled
- Check if “Strip Prefix” is enabled; you may need to adjust `path`
- Review wildcards and priority in [[en/Path-Matching]]

## Where to view request logs?
- After starting a service, the Run tool window shows “Intercept Wave Mock Server” with real-time color logs

## HTTPS supported?
- Currently HTTP only; HTTPS is on the [[en/Roadmap]]

## How does the Global Cookie work?
- Set cookie at the group level, then check “Use Global Cookie” in the mock
- The response returns it via `Set-Cookie`

## Do I need to restart after config changes?
- Running services are stopped automatically to apply changes; start again if needed

Back to [[en/Home]].
