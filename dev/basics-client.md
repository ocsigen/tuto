# Client-side only programming guide

You can write a Web application entirely in OCaml, without writing its server: a page that calls the Web API of somebody else, a tool that runs in the browser, a game, a widget in an existing Web site... The program is compiled to JavaScript or WebAssembly, and any Web server can host it as static files.

 **See it first:** take the [guided tour](https://ocsigen.org/client-only-examples/). It has nine pages to play with, each with its code. The tour itself is a client-side only program.

With the libraries of the Ocsigen project, the compiler checks your pages, and an interaction is a function that you read from top to bottom. Here is a game of reflexes, from section [Events](./#events). `let*` waits for an event or a delay, like `await` in JavaScript. `pad` is the button of the game, and `set_status` displays a message:

```ocaml
let rec game () =
  let click () = Lwt_js_events.click (To_dom.of_button pad) in
  let* _ = click () in
  set_status "Wait...";
  let* () = Lwt_js.sleep (1. +. Random.float 2.) in
  set_status "Click now!";
  let start = Unix.gettimeofday () in
  let* _ = click () in
  let time = Unix.gettimeofday () -. start in
  set_status (Printf.sprintf "%.0f ms" (1000. *. time));
  game ()
```
In this guide, you will write:

- [typed HTML](./#html): a page that is not valid does not compile;
- [interactions](./#events) written step by step, as in this game;
- [reactive pages](./#reactive), which follow your data;
- [typed calls to Web APIs](./#api), with [widgets](./#widgets) to display the result;
- an application with [several pages](./#pages), whose links are checked by the compiler.
You can use these libraries one by one. If you also write the server, client and server can be [one single program](./#server): read the [Client-server application programming guide](./basics.md). Most of what you will learn here remains true there.

## What do I need?

| --- | --- |
| **You want to...** | **Library** |
| build HTML and react to events | `js_of_ocaml-tyxml`, `js_of_ocaml-lwt` |
| ... with Eliom's tools: change the page easily, call Web APIs with typed parameters, write several pages | `eliom.client` |
| ... with ready-made widgets | `ocsigen-toolkit.client` |
This guide assumes that you know the *OCaml* language and the basics of *Lwt*, the concurrent programming library (read this [short tutorial](./lwt.md)). It uses the operators of `Lwt.Syntax`: `let* x = p in e` waits for the result `x` of promise `p`, and then runs `e`.

The repository [client-only-examples](https://github.com/ocsigen/client-only-examples) contains more than twenty small programs on the same subjects, ready to compile.

## A first program

Install the compiler and the libraries of the first sections:

```
opam install dune js_of_ocaml-compiler js_of_ocaml-ppx js_of_ocaml-lwt js_of_ocaml-tyxml
```
Create a directory with four files. First, `dune-project`:

```
(lang dune 3.17)
```
File `dune` asks for JavaScript instead of a native program, and copies the HTML page next to it. The `flags` line allows unused definitions, record fields and `open`s, which dune refuses by default. This is convenient while you try the examples of this page:

```
(executable
 (name main)
 (modes js)
 (flags (:standard -w -32-33-69))
 (preprocess (pps js_of_ocaml-ppx))
 (libraries js_of_ocaml js_of_ocaml-lwt js_of_ocaml-tyxml))

(alias
 (name default)
 (deps index.html main.bc.js))
```
File `index.html` is almost empty, since the program creates the content:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Hello</title>
    <script src="main.bc.js" defer></script>
  </head>
  <body></body>
</html>
```
With attribute `defer`, the program starts when the body of the page exists. Finally, `main.ml`:

```ocaml
open Js_of_ocaml_tyxml.Tyxml_js

let content =
  Html.(div [h1 [txt "Hello from OCaml"]; p [txt "It works!"]])

let () = Register.body [content]
```
The first line opens module `Tyxml_js` of library `js_of_ocaml-tyxml`. Two of its modules are used here: `Html` builds typed HTML elements, and `Register` puts them in the page.

Run `dune build`, and open `_build/default/index.html` in your browser.

`Register.body` adds elements at the end of the page. The next three sections define other elements. Write them before this line, and add them to its list: each section says which ones. To put a widget in an existing Web site, use `Register.id "my-widget" [...]`, which adds the elements to the one that has this `id`.

If something goes wrong, look at the console of the browser: exceptions are displayed there, as well as the output of `print_endline`.

The same program also compiles to [WebAssembly](./#wasm), without any change in the code.

## Typed HTML

`TyXML` has one function for each HTML element. It takes the list of the children, and an optional list `~a` of attributes:

```ocaml
let greeting =
  Html.(
    div
      ~a:[a_class ["greeting"]]
      [ p
          [ txt "This page is generated in the browser by "
          ; a ~a:[a_href "https://ocsigen.org/tyxml/"] [txt "TyXML"]
          ; txt "."
          ]
      ; ul (List.map (fun s -> li [txt s]) ["typed"; "checked"; "valid"])
      ])
```
Add `greeting` to the list of `Register.body`.

Invalid HTML does not compile. For example, a list cannot contain a paragraph directly:

```
Html.(ul [p [txt "Not a list item"]])
          ^^^^^^^^^^^^^^^^^^^^^^^^^
Error: This expression has type [> Html_types.p ] elt
       but an expression was expected of type [< Html_types.ul_content_fun ] elt
       ...
       The second variant type does not allow tag(s) `P
```
Texts are data, never HTML code: a text that comes from a user cannot inject a script in your page.

If you prefer the HTML syntax, use the `ppx of TyXML` which checks it in the same way. Install package `tyxml-ppx`, and add it to the `pps` in file `dune`:

```ocaml
let item s = [%html {|<li class="item">|} [Html.txt s] {|</li>|}]
```
This `item` is an element `li`: to see it, add `Html.ul [item "typed"; item "checked"]` to the list of `Register.body`.

Module `Tyxml_js.Svg` does the same for SVG pictures.

### From TyXML to the DOM

The *DOM* is the tree of objects that the browser displays. With `Tyxml_js`, an HTML element *is* a DOM node, and the functions of module `To_dom` give its Js\_of\_ocaml type. You can then use all the methods and properties of the browser, with the typed syntax of `js_of_ocaml-ppx`: `##.` for properties, `##` for methods, and `:=` to change a property.

```ocaml
open Js_of_ocaml

let field = Html.(input ~a:[a_input_type `Text] ())

let clear () =
  let input = To_dom.of_input field in
  input##.value := Js.string "";
  input##focus
```
Add `field` to the list of `Register.body`.

JavaScript strings and OCaml strings have different types: `Js.string` converts an OCaml string to a JavaScript string, and `Js.to_string` does the opposite. The types of the browser's objects are in module [`Js_of_ocaml.Dom_html`](https://ocsigen.org/js_of_ocaml/dev/js_of_ocaml/Js_of_ocaml/Dom_html/index.html).

## Events

### Handlers as attributes

The simplest way to react to a click is an attribute. The handler takes the event, and returns a boolean: `false` cancels the default action of the browser, such as following a link or sending a form.

```ocaml
let count = ref 0
let display = Html.txt "0"

let increment _ =
  incr count;
  (To_dom.of_pcdata display)##.data := Js.string (string_of_int !count);
  true

let counter =
  Html.(
    p [button ~a:[a_onclick increment] [txt "Click me"]; txt " "; display])
```
Add `counter` to the list of `Register.body`.

### Events as promises: `Lwt_js_events`

Handlers become hard to follow when an interaction has several steps: each handler must find out, from global variables, what happened before it.

Module [`Js_of_ocaml_lwt.Lwt_js_events`](https://ocsigen.org/js_of_ocaml/dev/js_of_ocaml-lwt/Js_of_ocaml_lwt/Lwt_js_events/index.html) takes another point of view: an event is something that you *wait for*. For each event, it has a function that returns a promise. For example, `click elt` completes at the next click on `elt`, with the event as its value. A sequence of events is then a sequence of instructions. Here is a game of reflexes: click on the button, wait for the signal, and click again as fast as you can. Function `Unix.gettimeofday` gives the time: add `unix` to the libraries.

```ocaml
open Js_of_ocaml_lwt
open Lwt.Syntax

let status = Html.txt ""
let set_status s = (To_dom.of_pcdata status)##.data := Js.string s

let pad = Html.(button [txt "Play"])

let rec game () =
  let click () = Lwt_js_events.click (To_dom.of_button pad) in
  let* _ = click () in
  set_status "Wait...";
  let* () = Lwt_js.sleep (1. +. Random.float 2.) in
  set_status "Click now!";
  let start = Unix.gettimeofday () in
  let* _ = click () in
  let time = Unix.gettimeofday () -. start in
  set_status (Printf.sprintf "%.0f ms" (1000. *. time));
  game ()

let () =
  Random.self_init ();
  Lwt.async game
```
Add `pad` and `status` to the list of `Register.body`.

No variable says whether the player must wait or click: the state of the game is the line where the program is. This is not a blocking program: during the `let*`, the browser does its work, and other parts of your program run. Start such a function with `Lwt.async`.

### Loops

`click` waits for one click. To handle the next ones too, use `clicks`: with an `s`, each function is a loop, which calls a handler for each event. The handler takes the event and the loop itself (the promise that `clicks` returns), and returns a promise. The second argument is there to stop the loop: see example `three_clicks` below.

```ocaml
let start_button = Html.(button [txt "Start a slow task"])

let () =
  let button = To_dom.of_button start_button in
  Lwt.async (fun () ->
      Lwt_js_events.clicks button (fun _event _loop ->
          button##.disabled := Js._true;
          set_status "Working...";
          let* () = Lwt_js.sleep 0.5 in
          set_status "Done";
          button##.disabled := Js._false;
          Lwt.return_unit))
```
Add `start_button` to the list of `Register.body`.

What happens if the user clicks while the handler is still running? You choose:

| --- | --- | --- |
| **Loop** | **Events during the handler** | **Use it for** |
| `clicks elt f`, or `seq_loop click elt f` | ignored | a button that sends a request: a double click does not send it twice |
| `buffered_loop click elt f` | queued, handled later one by one | when no event may be lost, with short handlers |
| `async_loop click elt f` | handled immediately, at the same time | independent actions |
| `limited_loop click elt f` | as `async_loop`, but only the last event of a burst is handled, after a delay | typing in a field, resizing the window |
For example, this loop handles the input of a search field when the user has stopped typing for 0\.3 seconds:

```ocaml
let () =
  let elt = To_dom.of_input field in
  let search _event _loop =
    set_status ("Searching " ^ Js.to_string elt##.value);
    Lwt.return_unit
  in
  Lwt.async (fun () ->
      Lwt_js_events.limited_loop Lwt_js_events.input ~elapsed_time:0.3 elt
        search)
```
Type in the field: the message appears when you stop.

Three things to know about handlers:

- To cancel the default action of the browser, call `Dom.preventDefault event` *before* the first `let*`. Afterwards, it is too late. In `buffered_loop` and `limited_loop`, it can be too late even then, because the handler does not always start immediately.
- The events that `clicks` or `submits` ignore keep their default action. If the user clicks twice on a link, or sends a form twice, the browser leaves your page at the second event. For links and forms, use `async_loop` or an attribute.
- If a handler raises an exception, the loop prints it in the console and goes on with the next event. Catch the errors that you want to show to the user with `Lwt.catch`.

### The first event wins: `Lwt.pick`

`Lwt.pick` takes a list of promises. When the first one is completed, it *cancels* the others. A cancelled event function or loop removes its handler from the page. For example, the game above could wait for the delay and for a click at the same time: if the click wins, the player was too early.

`Lwt.pick` is also all we need for drag and drop: move the element with the pointer, until the button is released. If the user presses Escape, or if the browser cancels the event (to scroll, for example), the element goes back to its place.

```ocaml
let position event =
  ( int_of_float (Js.to_float event##.clientX)
  , int_of_float (Js.to_float event##.clientY) )

let move_to elt (x, y) =
  elt##.style##.left := Js.string (Printf.sprintf "%dpx" x);
  elt##.style##.top := Js.string (Printf.sprintf "%dpx" y)

let rec escape () =
  let* event = Lwt_js_events.keydown Dom_html.document in
  if Dom_html.Keyboard_code.of_event event = Escape
  then Lwt.return_unit
  else escape ()

(* The whole life of a drag, from the event that starts it *)
let drag elt start =
  let x0, y0 = position start in
  let left, top = elt##.offsetLeft, elt##.offsetTop in
  (* The element gets the events of the pointer even outside of it *)
  elt##setPointerCapture start##.pointerId;
  Lwt.pick
    [ Lwt_js_events.pointermoves elt (fun event _ ->
          let x, y = position event in
          move_to elt (left + x - x0, top + y - y0);
          Lwt.return_unit)
    ; (let* _ = Lwt_js_events.pointerup elt in
       Lwt.return_unit)
    ; (let* () =
         Lwt.pick
           [ escape ()
           ; (let* _ = Lwt_js_events.pointercancel elt in
              Lwt.return_unit)
           ]
       in
       move_to elt (left, top);
       Lwt.return_unit)
    ]

let draggable elt =
  Lwt.async (fun () ->
      Lwt_js_events.pointerdowns elt (fun event _ -> drag elt event))

let box =
  Html.(
    div
      ~a:[a_style "position: absolute; touch-action: none; background: gold"]
      [txt "Drag me"])

let () = draggable (To_dom.of_div box)
```
Add `box` to the list of `Register.body`. The element must have a CSS position, such as `position: absolute`, and `touch-action: none` for touch screens. All the state of the interaction (`x0`, `left`...) is in local variables. Example `22-drag` also handles several fingers.

You can also stop a loop yourself. It is a promise, so `Lwt.cancel` works, and the handler gets it as second argument. The promise then fails with exception `Lwt.Canceled`. Catch it if you start the loop with `Lwt.async`, which would report it as an error, or if something must happen next.

```ocaml
(* Three clicks, not more *)
let three_clicks elt f =
  let n = ref 0 in
  Lwt.catch
    (fun () ->
      Lwt_js_events.clicks elt (fun event loop ->
          incr n;
          if !n = 3 then Lwt.cancel loop;
          f event))
    (function Lwt.Canceled -> Lwt.return_unit | exn -> Lwt.reraise exn)
```

## Reactive programming

In the counter above, we changed the text of the page by hand. When a value appears in several places, it is easy to forget one. With the [React](https://erratique.ch/software/react) library, you describe the page once, as a function of values that change, called *signals*. (This library is not related to the JavaScript framework with the same name.)

`React.S.create` returns a signal and the function that changes its value. `React.S.map` computes a signal from another one. Add `react` and `reactiveData` to the libraries:

```ocaml
let count, set_count = React.S.create 0
let parity =
  React.S.map (fun n -> if n mod 2 = 0 then "even" else "odd") count
```
Module `Tyxml_js.R` builds HTML from signals. The page is updated each time they change. There is no virtual DOM: only the nodes that depend on the signal change.

```ocaml
let counter =
  Html.(
    div
      [ p
          [ txt "Clicks: "
          ; R.Html.txt (React.S.map string_of_int count)
          ; txt ", "
          ; R.Html.txt parity
          ]
      ; button
          ~a:
            [ a_onclick (fun _ ->
                  set_count (React.S.value count + 1);
                  true)
            ]
          [txt "+1"]
      ; button
          ~a:
            [ a_onclick (fun _ -> set_count 0; true)
              (* An attribute that is present only when a signal is true *)
            ; R.filter_attrib (a_disabled ())
                (React.S.map (fun n -> n = 0) count)
            ]
          [txt "Reset"]
      ])
```
This `counter` replaces the first one in the page.

### Reactive lists

If you build a list of elements with `React.S.map`, all of them are created again at each change. Module [`ReactiveData.RList`](https://ocsigen.org/reactiveData/dev/ReactiveData/RList/index.html) has lists that send only the differences: adding an element adds one node to the page.

```ocaml
let tasks, handle = ReactiveData.RList.create ["Learn OCaml"]
let add_task s = ReactiveData.RList.snoc s handle

let task_list =
  R.Html.ul
    (ReactiveData.RList.map (fun task -> Html.(li [txt task])) tasks)

let add_button =
  Html.(
    button
      ~a:[a_onclick (fun _ -> add_task "Another task"; true)]
      [txt "Add a task"])
```
Add `task_list` and `add_button` to the list of `Register.body`.

If you have a signal of type `'a list React.S.t`, `RList.from_signal` converts it, and computes the differences.

### Data in signals, not HTML

Put your data in signals, and build the HTML from them with `R` and `RList.map`, as above. Do not put HTML elements in a signal: they are created again at each change. With the elements of Eliom (see below), it can even fail: React compares the old value and the new one with `=`, which raises `compare: functional value` if they contain event handlers.

### Signals or direct changes?

Use signals for the state of your application, when several parts of the page depend on it. A direct change is simpler, and sufficient, for a local effect: disable a button, append a line, move an element during a drag.

## Eliom's HTML

The next sections use Eliom: widgets, typed calls to Web APIs, and several pages. Eliom is a client-server framework, but its client library also works in a page that was not sent by an Eliom server. This is the *standalone mode*. Install Eliom:

```
opam install eliom
```
There is nothing to configure. Start a new program: copy `dune-project`, `dune` and `index.html` of the first program to a new directory. In file `dune`, `eliom.client` is now the only library: keep the other lines. In `main.ml`, module `Eliom.Content.Html` replaces `Tyxml_js`:

```ocaml
open Js_of_ocaml
open Lwt.Syntax
open Eliom.Content.Html

let list = D.ul []

let add _ =
  let item = D.li [F.txt "A new item "] in
  Manip.appendChild item
    (F.button
       ~a:[F.a_onclick (fun _ -> Manip.removeSelf item)]
       [F.txt "Remove"]);
  Manip.appendChild list item

let () =
  Manip.appendChildren (Manip.Elt.body ())
    [F.button ~a:[F.a_onclick add] [F.txt "Add"]; list]
```
What changes:

- Module `Manip` changes the page without conversion to DOM nodes: append or remove elements, replace their content, change their classes, etc.
- There are two sorts of elements. An element of module `D` is one DOM node, always the same: use it if you refer to the element later, with `Manip` or `To_dom`. An element of module `F` is only a description: each use creates a new node. Use `F` for all the other elements.
- Event handlers return `unit`. Call `Dom.preventDefault event` to cancel the default action of the browser.
- Reactive elements are in module `R`: `R.txt`, `R.ul`, etc.
The sections above remain valid: `To_dom.of_button` and the other functions give you a DOM node for `Lwt_js_events`, and signals are the same.

Read more in the manual about `HTML with Eliom` and the `standalone mode`.

## Widgets: Ocsigen Toolkit

`Ocsigen Toolkit` is a library of widgets for computers and touch screens. Install package `ocsigen-toolkit`, and add `ocsigen-toolkit.client` to the libraries in file `dune`. The examples of this section and of the next one continue the program above: add them at the end of `main.ml`.

Most widgets have a style sheet. They are in directory `css` of the package (`opam var ocsigen-toolkit:share`). Copy the ones you need into a directory `css` of your project, add `(glob_files css/*.css)` to the `deps` of file `dune`, and load them in `index.html`:

```html
<link rel="stylesheet" href="css/ot_icons.css">
<link rel="stylesheet" href="css/ot_popup.css">
<link rel="stylesheet" href="css/ot_spinner.css">
<link rel="stylesheet" href="css/ot_form.css">
```
A question to the user is a function that returns a promise of the answer:

```ocaml
let ask_before_deleting delete =
  let* ok =
    Ot.Popup.confirm
      [F.txt "Delete this item?"]
      [F.txt "Delete"]
      [F.txt "Cancel"]
  in
  if ok then delete ();
  Lwt.return_unit

let delete_button delete =
  F.button
    ~a:[F.a_onclick (fun _ -> Lwt.async (fun () -> ask_before_deleting delete))]
    [F.txt "Delete"]

let () =
  let item = D.p [F.txt "An item "] in
  Manip.appendChild item (delete_button (fun () -> Manip.removeSelf item));
  Manip.appendToBody item
```
A spinner is displayed during a computation, then replaced by its result:

```ocaml
let slow_content () =
  let* () = Js_of_ocaml_lwt.Lwt_js.sleep 1. in
  Lwt.return [F.p [F.txt "Loaded!"]]

let () =
  Manip.appendToBody (Ot.Spinner.with_spinner_no_lwt (slow_content ()))
```
Many widgets return an element and a signal of their value, so that you can combine them with reactive elements:

```ocaml
let () =
  let input, (name, _set_name) =
    Ot.Form.reactive_input ~a:[F.a_placeholder "Your name"] ()
  in
  Manip.appendChildren (Manip.Elt.body ())
    [input; F.p [F.txt "Hello "; R.txt name]]
```
Here are the main widgets. The examples show how to use each of them:

| --- | --- |
| **Widgets** | **Use** |
| [`Ot.Popup`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Popup/index.html), [`Ot.Tip`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Tip/index.html) | modal windows, questions, tooltips |
| [`Ot.Spinner`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Spinner/index.html) | content that takes time |
| [`Ot.Form`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Form/index.html), [`Ot.Toggle`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Toggle/index.html), [`Ot.Range`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Range/index.html) | inputs with signals, password field |
| [`Ot.Calendar`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Calendar/index.html), [`Ot.Time_picker`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Time_picker/index.html), [`Ot.Color_picker`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Color_picker/index.html) | date, time and colour |
| [`Ot.Carousel`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Carousel/index.html) | pages that you swipe, with bullets and buttons |
| [`Ot.Drawer`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Drawer/index.html), [`Ot.Tongue`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Tongue/index.html) | side menu, panel that slides from a side of the screen |
| [`Ot.Pulltorefresh`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Pulltorefresh/index.html) | pull a list down to refresh it |
| [`Ot.Picture_uploader`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Picture_uploader/index.html) | choose, preview and crop a picture |
| [`Ot.Page_transition`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Page_transition/index.html) | animation between two pages |

## Calling a Web API

In Eliom, a *service* is a typed description of a URL and its parameters. [`Eliom.Service.extern`](https://ocsigen.org/eliom/dev/eliom.client/Eliom/Service/index.html#val-extern) describes a service of another server. Here, the search page of a Web site, with one parameter `q`:

```ocaml
let search =
  Eliom.Service.extern ~prefix:"https://duckduckgo.com" ~path:[""]
    ~meth:(Eliom.Service.Get (Eliom.Parameter.string "q"))
    ()
```
The compiler then checks the parameters of the links and forms to this service:

```ocaml
let link = F.a ~service:search [F.txt "Search for OCaml"] "OCaml"

let form =
  F.Form.get_form ~service:search (fun q ->
      [ F.Form.input ~input_type:`Text ~name:q F.Form.string
      ; F.Form.input ~input_type:`Submit ~value:"Search" F.Form.string
      ])

let () = Manip.appendChildren (Manip.Elt.body ()) [link; form]
```

### Requests

`Eliom.Client.call_service` sends a request from the program, and returns the content of the response. Most Web APIs use JSON. Here we use [JSONPlaceholder](https://jsonplaceholder.typicode.com/), a public API for tests, and `ppx_deriving_yojson`, which generates conversion functions from the types. Install packages `yojson` and `ppx_deriving_yojson`, and add the first one to the libraries and the second one to the `pps` in file `dune`.

```ocaml
type post = {id : int; title : string} [@@deriving of_yojson {strict = false}]
type posts = post list [@@deriving of_yojson]

exception Unexpected_answer of string

let decode of_yojson text =
  match of_yojson (Yojson.Safe.from_string text) with
  | Ok v -> v
  | Error field -> raise (Unexpected_answer field)
  | exception Yojson.Json_error msg -> raise (Unexpected_answer msg)

let list_posts =
  Eliom.Service.extern ~prefix:"https://jsonplaceholder.typicode.com"
    ~path:["posts"]
    ~meth:(Eliom.Service.Get Eliom.Parameter.(int "userId" ** int "_limit"))
    ()

let get_posts user =
  let* text = Eliom.Client.call_service ~service:list_posts (user, 3) () in
  Lwt.return (decode posts_of_yojson text)
```
`strict = false` ignores the fields that your type does not have. The answer of a server that you do not control can change: decode it as soon as you receive it, and the rest of your program is well typed.

### Sending JSON, and headers

To send data in the body of the request, use the parameter type `Eliom.Parameter.raw_post_data`. Its value is `Some (content_type, content)`, or `None` if there is no body. Parameter `~headers` adds HTTP headers to this request, but not the content type, which goes with the content:

```ocaml
type new_post = {userId : int; title : string} [@@deriving to_yojson]

let create_post =
  Eliom.Service.extern ~prefix:"https://jsonplaceholder.typicode.com"
    ~path:["posts"]
    ~meth:
      (Eliom.Service.Post (Eliom.Parameter.unit, Eliom.Parameter.raw_post_data))
    ()

let add_post ~token new_post =
  let json = Yojson.Safe.to_string (new_post_to_yojson new_post) in
  let* text =
    Eliom.Client.call_service ~service:create_post
      ~headers:["Authorization", "Bearer " ^ token]
      ()
      (Some ("application/json", json))
  in
  Lwt.return (decode post_of_yojson text)
```
With methods `Put` and `Delete`, give only the type of the parameters of the URL. If the parameter is in the path, as in `/posts/1`, use `~path:["posts"; ""]` and a suffix: `Eliom.Service.Delete Eliom.Parameter.(suffix (int "id"))`. The body always has type `raw_post_data`: use `None` if there is none. Example `23-json` is a complete program that reads, creates and deletes.

### Errors

If the status of the response is not a success (2xx), `call_service` fails with `Eliom.Request.Failed_request`. The code is `0` if the server cannot be reached. Here, a spinner of [Ocsigen Toolkit](./#widgets) (library `ocsigen-toolkit.client`) displays the posts, or the error:

```ocaml
let message = function
  | Eliom.Request.Failed_request 0 -> "The server cannot be reached."
  | Eliom.Request.Failed_request code ->
      Printf.sprintf "The server answered with error %d." code
  | Unexpected_answer msg -> "Unexpected answer: " ^ msg
  | exn -> Printexc.to_string exn

let show_posts user =
  let* posts = get_posts user in
  let show ({id; title} : post) =
    F.li [F.txt (Printf.sprintf "%d. %s" id title)]
  in
  Lwt.return [F.ul (List.map show posts)]

let () =
  let fail exn = [F.p [F.txt (message exn)]] in
  Manip.appendToBody (Ot.Spinner.with_spinner_no_lwt ~fail (show_posts 1))
```
If you do not need the rest of Eliom, module `Js_of_ocaml_lwt.XmlHttpRequest` also sends requests, with URLs and parameters as strings.

### What the browser allows

- A page can read the answer of another server only if this server accepts it, with the [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) headers. Public APIs usually do. Before a request with a JSON body or with your own headers, the browser first sends an `OPTIONS` request, which the server must accept too. Otherwise, you get error `0`, and you need a server of your own between the two.
- Everybody can read your program. Never write a password or a secret key in it: ask the user to log in, and use the token that the API gives you.

## Several pages

An application often has several pages, with their own URLs: the user can bookmark them, open them in another tab, and use the back button. Module `Eliom.Standalone.Service` creates services that the client program implements itself.

Start a new program, with the same files `dune-project`, `dune` and `index.html`. File `main.ml` begins with the two services:

```ocaml
open Js_of_ocaml
open Eliom.Content.Html

module Service = Eliom.Standalone.Service

let home =
  Service.create ~path:(Eliom.Service.Path [""])
    ~meth:(Eliom.Service.Get Eliom.Parameter.unit) ()

let item =
  Service.create ~path:(Eliom.Service.Path ["item"])
    ~meth:(Eliom.Service.Get (Eliom.Parameter.int "id"))
    ()
```
Register a function for each service. It takes the parameters, already converted to OCaml values, and returns the page:

```ocaml
let page title content =
  F.html
    (F.head (F.title (F.txt title)) [])
    (F.body (F.h1 [F.txt title] :: content))

let () =
  Eliom.Registration.Html.register ~service:home (fun () () ->
      Lwt.return
        (page "Home"
           [ F.p [F.a ~service:item [F.txt "Item 42"] 42]
           ; F.Form.get_form ~service:item (fun id ->
                 [ F.Form.input ~input_type:`Number ~name:id F.Form.int
                 ; F.Form.input ~input_type:`Submit ~value:"Show" F.Form.string
                 ])
           ]));
  Eliom.Registration.Html.register ~service:item (fun id () ->
      Lwt.return
        (page (Printf.sprintf "Item %d" id)
           [F.p [F.a ~service:home [F.txt "Back to the home page"] ()]]));
  Lwt.async (fun () -> Eliom.Standalone.start ~default:home)
```
`Eliom.Standalone.start` displays the first page: the one of the current URL, or the default one if no service has this URL, or if a parameter is wrong. Its promise is resolved once the page is displayed. Call it only once, at the end of your program, after the registration of all the services.

The page of a service replaces the whole document, with its head. Load your style sheets there: add `F.css_link ~uri:(F.uri_of_string (fun () -> "/css/ot_popup.css")) ()` to the list of `F.head`. If the application is not at the root of the site, the URL begins with its directory.

Links and forms to these services are the same as above, but they do not leave the program: they call the function and replace the page. The URL changes in the address bar, and your variables and signals keep their values. A link with a wrong parameter, or to a service that is not defined, does not compile:

```
F.a ~service:item [F.txt "Item 42"] "42"
                                    ^^^^
Error: This constant has type string but an expression was expected of type
         int
```
Open this program through a Web server: from the file system, the URL does not change. For example, with Ocsigen Server:

```
opam install ocsigenserver
ocsigenserver --serve _build/default
```
and open `http://localhost:8080/` (use option `-P` for another port). To reload the page of a service, the server needs the configuration of section [Putting it online](./#deploy).

From your code, go to another page with `Eliom.Client.change_page`, which returns a promise. Write this function and the next ones before the registration of the pages, and use them there: for example, add `show_button` to the content of the home page.

```ocaml
let show_item id _event =
  Lwt.async (fun () -> Eliom.Client.change_page ~service:item id ())

let show_button = F.button ~a:[F.a_onclick (show_item 42)] [F.txt "Show"]
```

### Code that runs with a page

The function of a service creates elements that are not in the page yet. If you need them there, for example to know their size, use `Eliom.Client.onload`, which runs your code once the new page is displayed:

```ocaml
let focused_input () =
  let input = D.Form.input ~input_type:`Text D.Form.string in
  Eliom.Client.onload (fun () -> (To_dom.of_input input)##focus);
  input
```
What you attach to an element of the page disappears with it, but a loop on `Dom_html.document` or `Dom_html.window` continues on the next page. Cancel it with `Eliom.Client.onunload`, which runs your code when the user leaves the page. Call it inside `onload`, because the function of a service runs while the previous page is still there:

```ocaml
let on_key f =
  Eliom.Client.onload (fun () ->
      let loop =
        Js_of_ocaml_lwt.Lwt_js_events.keydowns Dom_html.document (fun event _ ->
            f (Dom_html.Keyboard_code.of_event event);
            Lwt.return_unit)
      in
      Eliom.Client.onunload (fun () -> Lwt.cancel loop))
```
For an animation between the pages, see [`Ot.Page_transition`](https://ocsigen.org/ocsigen-toolkit/dev/ocsigen-toolkit.client/Ot/Page_transition/index.html) and example `21-ot-page-transition`.

## A complete application

Example [`24-book-search`](https://github.com/ocsigen/client-only-examples/tree/main/examples/24-book-search) puts all this together in about 350 lines of OCaml. It searches for books in [Open Library](https://openlibrary.org/developers/api), a public API, and keeps a reading list in the browser.

- `open_library.ml` is the only module that knows the Web API. Its interface hides URLs and JSON:

  ```ocaml
  val search : string -> book list Lwt.t
val find : id -> book option Lwt.t
val description : id -> string option Lwt.t
  ```
- `reading_list.ml` contains the state of the application, a signal, and keeps it in the browser, with `Dom_html.window##.localStorage`. This is how a program without server remembers something for the next visit:

  ```ocaml
  val items : item list React.S.t
val mem : Open_library.id -> bool React.S.t
val add : item -> unit
val remove : Open_library.id -> unit
  ```
- `main.ml` has the three services and their pages: the reading list, the results of a search, and a book.
The number of books in the header, the list, and the button that adds or removes a book all depend on the same signal. They are always consistent, even if the user changes the list in another tab of the browser. The page of a book sends two requests at the same time, and displays a spinner meanwhile:

```ocaml
let book_page id () =
  let details () =
    let+ book, description =
      Lwt.both (Open_library.find id) (Open_library.description id)
    in
    ...
  in
  Lwt.return (page "Book" [loading details])
```
`let+` is like `let*`, but the expression after `in` is not a promise. Function `loading` displays the spinner, or a message if a request fails.

## Putting it online

Compile with `dune build --profile release`: the default profile is for development, and its files are much bigger. Then copy `index.html`, `main.bc.js` and your style sheets from `_build/default` to any Web server. Make sure that the server compresses the files.

### WebAssembly

The same program can be compiled to WebAssembly. Install `wasm_of_ocaml-compiler`. In file `dune`, write `(modes js wasm)` and add `main.bc.wasm.js` to the `deps`. In `index.html`, load `main.bc.wasm.js` instead of `main.bc.js`. Then copy `main.bc.wasm.js` and the directory `main.bc.wasm.assets` to the Web server.

Most browsers do not load WebAssembly from the file system. To try the program on your computer, use a Web server, as in section [Several pages](./#pages).

To learn more, read the manual of `Js_of_ocaml and Wasm_of_ocaml`.

### Applications with several pages

When a user opens the URL of a service, or reloads the page, the browser sends this URL to the Web server, which does not know it. Configure the server to answer all the unknown URLs with `index.html`. The program then displays the right page. With Ocsigen Server:

```
<ocsigen>
  <server>
    <port>8080</port>
    <logdir>log</logdir>
    <commandpipe>log/command</commandpipe>
    <extension findlib-package="ocsigenserver.ext.staticmod"/>
    <extension findlib-package="ocsigenserver.ext.deflatemod"/>
    <host>
      <static dir="www"/>
      <static regexp=".*" dest="www/index.html"/>
      <deflate compress="allbut"><type>image/*</type></deflate>
    </host>
  </server>
</ocsigen>
```
Save this file as `myapp.conf`. Next to it, create a directory `www` with your files, and an empty directory `log`. Start the server from this directory with `ocsigenserver -c myapp.conf`. It warns that the host has no default name: you can ignore this. The last line of `<host>` compresses the files. The server also answers with `index.html` when a file is missing: if a script or a style sheet does not load, check its URL.

As this page is now served at several paths, use absolute URLs in it, also for the style sheets: `<script src="/main.bc.js" defer></script>`. And if your application is not at the root of the site, give its directory before loading the program:

```html
<script>var __eliom_path = "/myapp/";</script>
<script src="/myapp/main.bc.js" defer></script>
```
In the configuration of Ocsigen Server, put the two `<static>` lines in `<site path="myapp">`...`</site>`.

## And with a server?

If one day you write the server too, you keep most of this code: Eliom's HTML, widgets, signals, links, forms and the functions that build the pages are the same in a [client-server Eliom application](./basics.md). The main change is that the server creates the services, with `Eliom.Service.create`. Client and server are then one single program. For example, function `show_posts` above does not change, and `get_posts` becomes a function of the server:

```ocaml
type%shared post = {id : int; title : string} [@@deriving json]

(* A function of the server... *)
let%rpc get_posts (user : int) : post list Lwt.t =
  Lwt.return
    [ {id = 1; title = Printf.sprintf "First post of user %d" user}
    ; {id = 2; title = "Computed by the server"} ]

(* ... called from the browser *)
let%client show_posts user =
  let* posts = get_posts user in
  let show ({id; title} : post) =
    F.li [F.txt (Printf.sprintf "%d. %s" id title)]
  in
  Lwt.return [F.ul (List.map show posts)]
```
There is no URL, no JSON and no decoder to write, and the compiler checks the call. The functions that build your pages can also run on both sides.

## Going further

- To write only a server, read the [Server-side website programming guide](./basics-server.md).
- A client-server application can also become an Android and iOS application, with the same code: read [Mobile applications with Ocsigen](./mobile.md).
- For an application in several languages, [ocsigen-i18n](https://github.com/ocsigen/ocsigen-i18n) turns your translations into OCaml functions. A missing translation stops the build.
- Reference manuals: `Js_of_ocaml`, `TyXML`, `Lwt`, `Eliom` and `Ocsigen Toolkit`.
- To call an existing JavaScript library, read how to `bind JavaScript code` in the manual of Js\_of\_ocaml.
