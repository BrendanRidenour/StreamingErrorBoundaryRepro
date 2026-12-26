# A widget that throws inside an ErrorBoundary takes down the whole [StreamRendering] page

Repro for a dotnet/aspnetcore issue: on a page with `[StreamRendering]`, a component that renders and is removed in the same render batch makes the whole request fail. Here, one widget of a dashboard throws inside an `ErrorBoundary`. Visitors should see the boundary's `ErrorContent` in that widget, but plain error text replaces the whole page. The same dashboard on a page without `[StreamRendering]` works.

The first commit is the unmodified `dotnet new blazor -int None --no-https -n Repro` output. The second commit adds `Dashboard.razor`, `Widget.razor` and `OrderCount.razor` in `Repro/Components/Pages`, the `/streamed` and `/not-streamed` pages, links to them on the start page and this README.

## Run

```
cd Repro
dotnet run
```

Open http://localhost:5153. The start page links to both pages.

## Steps

1. Open http://localhost:5153/streamed. The page shows `Loading...`. After one second, the menu, the heading and the dashboard are all replaced by plain text that starts with `System.ArgumentException: The renderer does not have a component with ID 26.`
2. Open http://localhost:5153/not-streamed. The only difference is that this page has no `@attribute [StreamRendering]`. After one second, the dashboard appears, and its Orders widget says `Not available right now.`

## Expected

`/streamed` ends up showing the same dashboard as `/not-streamed`.

## Cause

`OrderCount` throws in `OnInitialized`, after the `Widget` around it has rendered. The `ErrorBoundary` removes both and renders its `ErrorContent` instead, all in one render batch.

`EndpointHtmlRenderer.SendBatchAsStreamingUpdate` then looks up the depth of every component that the batch updated. The removed `Widget` is still in that list, but the renderer no longer has it, so the lookup throws and the request fails.
