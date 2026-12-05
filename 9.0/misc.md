# Traditional web interaction in a client-server app

## Multi-user collaborative drawing application

We now want to turn our collaborative drawing application into a multi-user one. Each user will have their own drawing, where everyone can draw.

See the [full code of examples](https://github.com/ocsigen/graffiti/tree/master/extended/).

### Split application into multiple files and using several canvases

**Concepts**

Complex eliom project<br/>Unique elements

We first build a multi-canvas drawing application. Each drawing has its own URL. Everyone can create a new drawing by going to the corresponding URL.

We need to refactor some parts. In particular, we need to handle different drawings separately. To do this, we turn all global variables, like the bus, into local ones.

When an application grows, it becomes useful to split it into multiple files. For example, we will split graffiti into 4 files.

- `lib/common.eliom`, which will be part of both client and server, containing shared types and declarations,
- `lib/client.eliom`, client-only part of the application,
- `lib/server.ml`, server-only part of the application, and
- `app/graffiti.eliom`, which is the only part where we need to include both client-side and server-side code.
We start from the project of the [Graffiti tutorial](./application.md), with its CSS files (`graffiti.css` and `ot_color_picker.css`, and their rules in the `dune` file at the root of the project).

The first three files go to the library in directory `lib/`, which Eliom distillery created for this purpose. Its modules have the same names on the server and the client, so that the client-side program can use the types of `Common` in values sent by the server. The library needs Ocsigen Toolkit and Cairo: add them to the invocation of `ocsigen-dune-rules` at the top of `lib/dune`, then run `dune runtest --auto-promote`:

```
   graffiti_lib
   --eliom-libraries
   ocsigen-toolkit
   --server-libraries
   cairo2
```
Like any `.ml` file of this library, `server.ml` is compiled for the server only. Files `common.eliom` and `client.eliom` use the annotations `[%%shared.start]` and `[%%client.start]`, which set the side of all the definitions that follow.

#### `common.eliom`

It contains what was previously in `[%shared ... ]`

```ocaml
[%%shared.start]

type messages =
  ((int * int * int) * int * (int * int) * (int * int))
  [@@deriving json]

let width = 700
let height = 400
```

#### `client.eliom`

It is almost the same code as the client-side code of the previous version, with the difference that what was previously in the function `init_client` is now in the function `launch_client_canvas`.

```ocaml
[%%client.start]

open Js_of_ocaml
open Js_of_ocaml_lwt
open Eliom.Content
open Lwt.Syntax

let draw ctx ((r, g, b), size, (x1, y1), (x2, y2)) =
  let color = CSS.Color.string_of_t (CSS.Color.rgb r g b) in
  ctx##.strokeStyle := (Js.string color);
  ctx##.lineWidth := Js.float (float size);
  ctx##beginPath;
  ctx##(moveTo (Js.float (float x1)) (Js.float (float y1)));
  ctx##(lineTo (Js.float (float x2)) (Js.float (float y2)));
  ctx##stroke

(* type containing all informations we need to stop interaction
   inside the page *)
type drawing_canceller =
    { message_thread : unit Lwt.t;
      (* the thread reading messages from the bus *)
      drawing_thread : unit Lwt.t;
      (* the thread handling mouse events *)
    }

let stop_drawing { message_thread; drawing_thread } =
  Lwt.cancel message_thread;
  Lwt.cancel drawing_thread
```
`Lwt.cancel t` cancels the promise `t`: here, it stops the loop reading the messages of the bus, and the loop handling mouse events. Option `~cancel_handler:true` of `mousedowns` makes the cancellation also stop a drawing in progress. For more information, see the `Lwt programming guide` and `Eliom.Bus`.

```ocaml
let launch_client_canvas bus image_elt canvas_elt slider =
  let canvas = Html.To_dom.of_canvas canvas_elt in
  let ctx = canvas##(getContext (Dom_html._2d_)) in
  ctx##.lineCap := Js.string "round";

  let img = Html.To_dom.of_img image_elt in
  let copy_image () = ctx##(drawImage img (Js.float 0.) (Js.float 0.)) in
  if Js.to_bool (img##.complete)
  then copy_image ()
  else img##.onload := Dom_html.handler
    (fun _ -> copy_image (); Js._false);

  (* The color palette: *)
  let colorpicker, cp_sig = Ot.Color_picker.make () in
  Html.Manip.appendChild (Html.Manip.Elt.body ()) colorpicker;

  let x = ref 0 and y = ref 0 in
  let set_coord ev =
    let x0, y0 = Dom_html.elementClientPosition canvas in
    x := truncate (Js.to_float ev##.clientX) - x0;
    y := truncate (Js.to_float ev##.clientY) - y0
  in
  let compute_line ev =
    let oldx = !x and oldy = !y in
    set_coord ev;
    let h, s, v = Eliom.Shared.React.S.value cp_sig in
    let r, g, b = Ot.Color_picker.hsv_to_rgb h s v in
    let rgb = int_of_float r, int_of_float g, int_of_float b in
    let size_slider = Html.To_dom.of_input slider in
    let size = int_of_string (Js.to_string size_slider##.value) in
    (rgb, size, (oldx, oldy), (!x, !y))
  in
  let line ev =
    let v = compute_line ev in
    Lwt.async (fun () -> Eliom.Bus.write bus v);
    draw ctx v;
    Lwt.return ()
  in
  let t = Lwt_stream.iter (draw ctx) (Eliom.Bus.stream bus) in
  let drawing_thread =
    Lwt_js_events.(
      mousedowns ~cancel_handler:true canvas (fun ev _ ->
        Dom.preventDefault ev;
        set_coord ev;
        let* () = line ev in
        Lwt.pick [mousemoves Dom_html.document (fun a _ -> line a);
                  let* ev = mouseup Dom_html.document in line ev]))
  in
  { message_thread = t;
    drawing_thread = drawing_thread }
```

#### `server.ml`

It contains almost all the server parts of the code.

```ocaml
open Eliom.Content
open Common

module My_app =
  Eliom.Registration.App (struct
    let application_name = "graffiti"
    let global_data_path = None
  end)
```
The main difference is that the bus is now local.

```ocaml
let launch_server_canvas () =
  let bus = Eliom.Bus.create [%json: messages] in

  let draw_server, image_string =
    let rgb_ints_to_floats (r, g, b) =
      float r /. 255., float g /. 255., float b /. 255. in
    let surface = Cairo.Image.create Cairo.Image.ARGB32 ~w:width ~h:height in
    let ctx = Cairo.create surface in
    ((fun (rgb, size, (x1, y1), (x2, y2)) ->

      (* Set thickness of brush *)
      let r, g, b = rgb_ints_to_floats rgb in
      Cairo.set_line_width ctx (float size) ;
      Cairo.set_line_join ctx Cairo.JOIN_ROUND ;
      Cairo.set_line_cap ctx Cairo.ROUND ;
      Cairo.set_source_rgb ctx r g b ;

      Cairo.move_to ctx (float x1) (float y1) ;
      Cairo.line_to ctx (float x2) (float y2) ;
      Cairo.Path.close ctx ;

      (* Apply the ink *)
      Cairo.stroke ctx ;
     ),
     (fun () ->
       let b = Buffer.create 10000 in
       (* Output a PNG in a string *)
       Cairo.PNG.write_to_stream surface (Buffer.add_string b);
       Buffer.contents b
     ))
  in
  Lwt.async (fun () -> Lwt_stream.iter draw_server (Eliom.Bus.stream bus));
  bus, image_string

let graffiti_info = Hashtbl.create 0

let imageservice =
  Eliom.Registration.String.create
    ~path:(Eliom.Service.Path ["image"])
    ~headers:
       (Cohttp.Header.add_list (Cohttp.Header.init ())
          [(Ocsigen_http.Header.Name.(to_string cache_control), "no-cache") ;
           (Ocsigen_http.Header.Name.(to_string expires), string_of_int 0)])
    ~meth:
      (Eliom.Service.Get
         (let open Eliom.Parameter in string "name" ** int "q"))
    (* we add another parameter for the browser not to cache: at least
       for chrome, there is no way to force the browser to reload the
       image without leaving the application *)
    (fun (name, _) () ->
      match Hashtbl.find_opt graffiti_info name with
      | Some (_, image_string) -> Lwt.return (image_string (), "image/png")
      | None -> Lwt.fail Eliom.Common.Eliom_404)

let get_bus (name : string) =
  (* create a new bus and image_string function only if it did not exist *)
  match Hashtbl.find_opt graffiti_info name with
  | Some (bus, _) -> bus
  | None ->
      let bus, image_string = launch_server_canvas () in
      Hashtbl.add graffiti_info name (bus, image_string);
      bus
```
The main page now contains only a form to choose to which drawing you want to go. The drawing will be sent by the `multigraffiti_service` service, registered in `graffiti.eliom`.

```ocaml
let main_service =
  Eliom.Service.create
    ~path:(Eliom.Service.Path [""])
    ~meth:(Eliom.Service.Get (Eliom.Parameter.unit))
    ()

let multigraffiti_service =
  Eliom.Service.create
    ~path:(Eliom.Service.Path [""])
    ~meth:(Eliom.Service.Get (Eliom.Parameter.(suffix (string "name"))))
    ()

let choose_drawing_form () =
  Html.D.Form.get_form ~service:multigraffiti_service
    (fun (name) ->
       [Html.D.p [
           Html.D.txt "drawing name: ";
           Html.D.Form.input ~input_type:`Text ~name
             Html.D.Form.string;
           Html.D.br ();
           Html.D.Form.input ~input_type:`Submit ~value:"Go"
             Html.D.Form.string
         ]])

let make_page body =
  let css file =
    Html.D.css_link
      ~uri:(Html.D.make_uri ~service:(Eliom.Service.static_dir ()) ["css"; file])
      ()
  in
  Lwt.return
    (Html.D.html
       (Html.D.head
          (Html.D.title (Html.D.txt "Graffiti"))
          [css "graffiti.css"; css "ot_color_picker.css"])
       (Html.D.body body))

let () = My_app.register ~service:main_service
  (fun () () ->
    make_page [Html.D.h1 [Html.D.txt "Welcome to Multigraffiti"];
               choose_drawing_form ()])
```
**Concept: Global node and scripts**

Sometimes we need to control when a script is loaded and reloaded on page change. Since clicking on links in an Eliom application do not reload the entire page, already loaded libraries stay loaded. But if we simply add a script to each page, it will be loaded each time. We usually don't want that.

Using `Eliom.Content.Html.Id.create_global_elt` we can create an xml node manipulated 'by reference'. If a reference to a script node is included in a page, it will only be loaded the first time it appears in the header. For example:

```ocaml
let my_script =
  Html.Id.create_global_elt
    (Html.D.js_script
       ~uri:(Html.D.make_uri ~service:(Eliom.Service.static_dir ())
               ["mylib.js"])
       ())
```

#### `graffiti.eliom`

Here is the code that mixes client and server parts.

We first open the corresponding modules for each parts of the application.

```ocaml
open%server Eliom.Content.Html.D
open%server Common
open%client Client
open%server Server
```
And we register the service sending a drawing. The handler initializes the client-side program by side effects in a client value.

```ocaml
let%server counter = ref 0

let%server () =
  My_app.register ~service:multigraffiti_service (fun name () ->
    (* Some browsers won't reload the image, so we force
       them by changing the url each time. *)
    incr counter;
    let image =
      img ~alt:name
        ~src:(make_uri ~service:imageservice (name, !counter)) ()
    in
    let slider =
      Form.input
        ~a:[
          a_id "slider";
          a_input_min (`Number 1);
          a_input_max (`Number 80)
        ]
        ~input_type:`Range
        Form.int
    in
    let canvas =
      canvas ~a:[a_width width; a_height height]
        [txt "your browser doesn't support canvas"; br (); image]
    in
    let bus = get_bus name in
    ignore [%client
      (let canceller =
         launch_client_canvas ~%bus ~%image ~%canvas ~%slider
       in
       Eliom.Client.onunload (fun () -> stop_drawing canceller)
       : unit)
    ];
    make_page
      [h1 [txt name];
       choose_drawing_form ();
       canvas;
       div [slider]])
```
The function registered by `Eliom.Client.onunload` will be called when the page changes inside the application: the client-side program keeps running, so we stop the loops of the previous drawing.

At this point, you can compile and run your application (`dune build`, then `dune exec graffiti`), and go to [http://localhost:8080/](http://localhost:8080/).

### Mixing client-server application with traditional web interaction

We now want to restrict the site to connected users.

We add the code handling users to `server.ml`, after the definition of `make_page` (and add `open Lwt.Syntax` at the beginning of the file). It is adapted from the [previous tutorial](./interaction.md), but stores the users in an Ocsipersist table, and uses session groups:

```ocaml
let connection_service = Eliom.Service.create
    ~path:Eliom.Service.No_path
    ~meth:(Eliom.Service.Post (
      Eliom.Parameter.unit,
      Eliom.Parameter.(string "name" ** string "password")
    ))
    ()

let disconnection_service = Eliom.Service.create
    ~path:Eliom.Service.No_path
    ~meth:(Eliom.Service.Post (Eliom.Parameter.unit, Eliom.Parameter.unit))
    ()

let create_account_service =
  Eliom.Service.create
    ~path:Eliom.Service.No_path
    ~meth:(Eliom.Service.Post
             (Eliom.Parameter.unit,
              Eliom.Parameter.(string "name" ** string "password")))
    ()

let user_table = Ocsipersist.Polymorphic.open_table "user_table"

let check_pwd name pwd =
  let* user_table = user_table in
  Lwt.catch
    (fun () ->
      let* saved_password = Ocsipersist.Polymorphic.find user_table name in
      Lwt.return (pwd = saved_password))
    (function Not_found -> Lwt.return false | exn -> Lwt.reraise exn)

let () = Eliom.Registration.Action.register
  ~service:create_account_service
  (fun () (name, pwd) ->
    let* user_table = user_table in
    (* Refuse a name that is already taken. Two simultaneous requests
       for the same new name could still both succeed. *)
    Lwt.catch
      (fun () ->
        let* _ = Ocsipersist.Polymorphic.find user_table name in
        Lwt.return_unit)
      (function
        | Not_found -> Ocsipersist.Polymorphic.add user_table name pwd
        | exn -> Lwt.reraise exn))

let () = Eliom.Registration.Action.register
  ~service:connection_service
  (fun () (name, password) ->
    let* ok = check_pwd name password in
    if ok
    then Eliom.State.set_volatile_data_session_group
        ~scope:Eliom.Common.default_session_scope name;
    Lwt.return ())

let () =
  Eliom.Registration.Action.register
    ~service:disconnection_service
    (fun () () ->
      Eliom.State.discard ~scope:Eliom.Common.default_session_scope ())

let disconnect_box () =
  Html.D.Form.post_form ~service:disconnection_service
    (fun _ ->
       [Html.D.p [
           Html.D.Form.input
             ~input_type:`Submit ~value:"Log out"
             Html.D.Form.string
         ]
       ]) ()

let login_name_form service button_text =
  Html.D.Form.post_form ~service
    (fun (name1, name2) ->
       [Html.D.p [
           Html.D.txt "login: ";
           Html.D.Form.input ~input_type:`Text ~name:name1
             Html.D.Form.string;
           Html.D.br ();
           Html.D.txt "password: ";
           Html.D.Form.input ~input_type:`Password ~name:name2
             Html.D.Form.string;
           Html.D.br ();
           Html.D.Form.input ~input_type:`Submit ~value:button_text
             Html.D.Form.string
         ]]) ()
```
*Warning:* for the sake of simplicity, this example stores the passwords in clear. A real application must store a hash of each password instead. `Ocsigen Start` does it for you, and provides the whole user management.

We make a customized registration module such that disconnected users (those for which the session group is not set), are automatically shown a connection box. This way the other pages can assume that the username is always available.

```ocaml
let default_content () =
  make_page
    [Html.D.h1 [Html.D.txt "Welcome to Multigraffiti"];
     Html.D.h2 [Html.D.txt "log in"];
     login_name_form connection_service "Connect";
     Html.D.h2 [Html.D.txt "create account"];
     login_name_form create_account_service "Create account";]

module Connected_translate =
struct
  type page = string -> My_app.page Lwt.t
  let translate page =
    match Eliom.State.get_volatile_data_session_group
      ~scope:Eliom.Common.default_session_scope () with
    | None -> default_content ()
    | Some username -> page username
end

module Connected =
  Eliom.Registration.Customize (My_app) (Connected_translate)
```
The handlers registered with module `Connected` return a function taking the name of the user. Operator `!%` turns a handler taking the name as third parameter into such a handler.

We replace the previous `main_service` registration:

```ocaml
let () = My_app.register ~service:main_service
  (fun () () ->
    make_page [Html.D.h1 [Html.D.txt "Welcome to Multigraffiti"];
               choose_drawing_form ()])
```
by:

```ocaml
let ( !% ) f = fun a b -> Lwt.return (fun c -> f a b c)

let () = Connected.register
  ~service:main_service
  !% (fun () () username ->
    make_page
      [Html.D.h1 [Html.D.txt ("Welcome to Multigraffiti " ^ username)];
       choose_drawing_form ()])
```
In `graffiti.eliom`, we register the drawing pages with `Connected` too, and add a call to `disconnect_box`:

```ocaml
  Connected.register ~service:multigraffiti_service !% (fun name () _username ->
    ...
    make_page
      [h1 [txt name];
       disconnect_box ();
       choose_drawing_form ();
       canvas;
       div [slider]])
```
[prev](./interaction.md)
