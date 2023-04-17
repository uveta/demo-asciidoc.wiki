# Syntax

## Paragraphs

Don’t worry about gumberoos or splintercats. Something far more fearsome plagues the days, nights, and inbetweens. Wolpertingers.

Wolpertingers are [ravenous beasts](https://en.wikipedia.org/wiki/Wolpertinger).

Another [url](https://www.google.com) example.

## Lists

### Unordered list

  - Unordered list
    
      - Nested list item
        
          - Deeper nested list item

### Ordered list

1.  Ordered list
    
    1.  Level 2 list item
        
        1.  Level 3 list item

### Checklist

1.  \[\*\] Checklist

2.  \[x\] also checked

3.  \[ \] not checked

4.  normal list item

## Media

### Images

    image::sunset.jpg[]

![sunset](images/sunset.jpg)

### Audio

    audio::audio/ocean-waves.wav[]

### Video

    video::video/video-file.mp4[width=640,start=60,opts=autoplay]

## Tables

<table>
<caption>Browsers</caption>
<colgroup>
<col style="width: 22%" />
<col style="width: 22%" />
<col style="width: 55%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Firefox</p></td>
<td><p>Browser</p></td>
<td><p>Mozilla Firefox is an open source web browser.</p>
<p>It’s designed for:</p>
<ul>
<li><p>standards compliance</p></li>
<li><p>performance</p></li>
<li><p>portability</p></li>
</ul>
<p><a href="https://getfirefox.com">Get Firefox</a>!</p></td>
</tr>
</tbody>
</table>

## Source code

**Minimal C\# web host setup.**

``` csharp
var builder = WebApplication.CreateBuilder(args);
// Add services to the container.
builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
var app = builder.Build();
// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

## Breaks

**horizontal**

**break**

**page**

**break**

## CSS Styling

  - Goal 1

  - Goal 2

## Other

  - Footnotes

  - Markdown syntax compatibility

# C4 Diagrams

## Context

![diagram c4 context](images/diagram-c4-context.svg)

## Container

![diagram c4 container](images/diagram-c4-container.svg)

## Deployment

![diagram c4 deployment](images/diagram-c4-deployment.svg)
