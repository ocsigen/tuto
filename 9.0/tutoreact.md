# Client server reactive application with Ocsigen

This is a short tutorial showing how to implement a simple reactive client-server application using Js\_of\_ocaml, Eliom and Ocsigen Start.

We are going to implement an application that can display a list of messages and that allows connected users to add new messages.

You will learn:

- How to use Ocsigen Start to quickly build an application with user management.
- How to create a client-server reactive interface: the HTML is generated indifferently server-side or client-side, and contains reactive parts that are updated automatically when the data change.
- How to implement a notification system for your application. Users are notified when a new item (a message in our case) arrives.

## First step: a basic application with user management

Ocsigen Start contains a set of higher level libraries for Eliom (user management, tips, notifications). It also contains a template for `eliom-distillery` that creates an application with user management. You can use this template as a starting point for your project.

```
eliom-distillery -name tutoreact -template os
```
This template is using PostgreSQL to store the data. You need a recent version of Postgresql installed on your system (see [Your first app in 5 minutes](./start.md) for the other dependencies). With that available, from the new `tutoreact` directory, you can create the local database and start the database server:

```
make db-init
make db-create
make db-update
```
Compile and run the program:

```
make test.byte
```
Go to `http://localhost:8080`, you should see the welcome page. You can now register a user and log in. Because the send mail function is not configured, the activation links will be printed on the console you started the server with.

At any point, if you want to get back to this tutorial later, you may need to start the database again:

```
make db-start
```
While doing this tutorial, if you plan to work on another Ocsigen project requiring a database, do not forget to stop the tutorial's database beforehand:

```
make db-stop
```

## Display messages from db

To make this example more realistic, let's suppose that we do not want to display all the messages in the database, but only a few of them.

In this tutorial, we will not focus on the implementation details of the database part. Create a new file named `lib/tutoreact_messages.eliom`. From now on, if not explicitly specified, the code we are going to write will go there.

Start the file with:

```ocaml
open%server Eliom.Content.Html.D
open%server Lwt.Syntax
```
`Eliom.Content.Html.D` provides the functions to build HTML, and `Lwt.Syntax` the `let*` notation for Lwt promises ([Lwt in 5 minutes](./lwt.md)). For now, we only use them on the server side.

We are going to create a module `Db` containing these functions:

```ocaml
val get_messages : unit -> int list Lwt.t
val get_message : int -> string Lwt.t
val add_message : string -> int Lwt.t
```
You can try to make your own implementation using for instance pgocaml. Here's our implementation using Ocsipersist:

```ocaml
[%%server
module Db = struct
  let db = Ocsipersist.Polymorphic.open_table "messages"

  let last_key =
    Eliom.Reference.eref
      ~persistent:("index", [%json: int])
      ~scope:Eliom.Common.global_scope (-1)

  let get_message id =
    let* db = db in
    Ocsipersist.Polymorphic.find db (string_of_int id)

  let get_messages () =
    let* index = Eliom.Reference.get last_key in
    let rec aux n l = if n > index then l else aux (n+1) (n::l) in
    Lwt.return (aux 0 [])

  let lock = Lwt_mutex.create ()

  let add_message v =
    Lwt_mutex.with_lock lock (fun () ->
      let* index = Eliom.Reference.get last_key in
      let index = index + 1 in
      let* () = Eliom.Reference.set last_key index in
      let* db = db in
      let* () = Ocsipersist.Polymorphic.add db (string_of_int index) v in
      Lwt.return index)
end]
```
Add the following code:

```ocaml
let%server display _userid_o =
  let* messages = Db.get_messages () in
  let* l =
    Lwt_list.map_s
      (fun id ->
        let* msg = Db.get_message id in
        Lwt.return (li [txt msg]))
      messages
  in
  Lwt.return [ul l]
```
The parameter `_userid_o` is the optional identifier of the connected user (the `_` prefix tells the compiler that it is not used yet).

Depending on your database, it is probably more efficient to fetch all messages and their identifiers using only one request. Here we use `Lwt_list.map_s` to do the requests sequentially.

The content of the main page is defined in the file `lib/tutoreact_handlers.eliom`. Add `open%server Lwt.Syntax` at the beginning of this file, and replace the code of `main_service_handler` by:

```ocaml
let%server main_service_handler userid_o () () =
  let* content = Tutoreact_messages.display userid_o in
  Tutoreact_container.page userid_o content
```
The `main_service_handler` you just replaced was shared (defined both on the server and the client). It is now defined on the server only. Therefore, we also need to change two other files to take into consideration this modification.

In the file `lib/tutoreact_handlers.eliomi`, replace `val%shared main_service_handler` by `val%server main_service_handler`.

In the file `lib/tutoreact.eliom`, the services are registered in a `let%shared () = ...` block. Remove the registration of `Os.Services.main_service` from this block, and register it in a server-only block:

```ocaml
let%server () =
  Tutoreact_base.App.register ~service:Os.Services.main_service
    (Tutoreact_page.Opt.connected_page Tutoreact_handlers.main_service_handler)
```
Compile and run (`make test.byte`) to see if everything is fine. The page shows an empty list of messages for now.

## Adding new messages

### Add an input in the page, for connected users

To add an input in the page for connected users, replace the function `display` by the following version:

```ocaml
let%server display_messages () =
  let* messages = Db.get_messages () in
  let* l =
    Lwt_list.map_s
      (fun id ->
        let* msg = Db.get_message id in
        Lwt.return (li [txt msg]))
      messages
  in
  Lwt.return (ul l)

let%server display userid_o =
  let* messages = display_messages () in
  let l =
    match userid_o with
    | None -> []
    | _ -> [Raw.input ~a:[a_input_type `Text;
                          a_style "border-style:solid"] ()]
  in
  Lwt.return (messages :: l)
```

### Make function `Db.add_message` accessible from the client

To be able to call a function from the client-side program, use `let%rpc`. Add this function before `display`:

```ocaml
let%rpc add_message myid (value : string) : unit Lwt.t =
  let* _ = Db.add_message value in
  Lwt.return ()
```
The first parameter, `myid`, follows a convention of Ocsigen Start: it is the identifier of the connected user, and the function fails if nobody is connected. The caller does not give it: the client-side program calls `add_message value`. The type annotations of the other parameters describe the data sent by the client. They are used to check this data on the server side before using it.

### Bind the input to call the function

To call the function from the client program, we will define a *client value*, a client-side expression that is accessible server-side. The client value will be executed client-side after the page is loaded. The syntax for client values of type `t` is `[%client (... : t)]`.

Replace the second branch of the `match` in the function `display` by:

```ocaml
| _ ->
    let inp = Raw.input ~a:[a_input_type `Text; a_style "border-style:solid"] () in
    let _ = [%client
      (let open Js_of_ocaml_lwt.Lwt_js_events in
       let inp = Eliom.Content.Html.To_dom.of_input ~%inp in
       async (fun () -> changes inp (fun _ _ ->
         let value = Js_of_ocaml.Js.to_string inp##.value in
         inp##.value := Js_of_ocaml.Js.string "";
         add_message value))
       : unit)
    ] in
    [inp]
```
- We use module `Lwt_js_events` to manage events.
- The syntax `~%v` allows using a server-side value `v` client-side.
- `Eliom.Content.Html.To_dom.of_input` returns the JS element corresponding to the OCaml value `~%inp`.
- `Lwt_js_events.async` is similar to `Lwt.async`.
- `obj##.a` allows the access to the field `a` of the JavaScript object `obj` (see Js\_of\_ocaml PPX extension).
- `changes` takes a JS element and a function that will be executed every time a "change" event is received on this element.
This function gets the value of the input, resets the content of the input, and calls our server-side function. Do not forget the conversions between OCaml strings and JS strings since they are different\!

Compile and run the program again. Now the messages should be added in the database whenever you use the input. However you need to refresh the page to display them.

## Structure of a client-server application

We have seen how to send data to the server without stopping the client-side program. Now we want to automatically update the page when new messages are sent. Generally, the main difference between a web application and a website is that in the case of a web application, a client-side program runs and persists across HTTP calls (remote procedure calls or page changes). The client process must be able to receive notifications from the server and update the page accordingly, without regenerating it entirely. It is common practice to generate the full interface client-side. But this is not suitable for all cases. It is usually better to keep the old-style web interaction and generate pages server-side, for example to enable search engine indexing. In this tutorial, we will see how to generate pages indifferently (and with the same code) from both sides.

In this section, we will see how to implement this kind of applications very concisely thanks to three notions:

- The client-server cache of data
- Reactive pages
- Notification system
You will be able to test once you finish the three following sections\!

### Client-server cache

The module `Eliom.Cscache` implements a cache of data, an association table where you will put the data of your application client-side. For the sake of uniformity (as we want to use it in shared sections), the cache is also implemented server-side, with scope "request". This avoids retrieving the same data from the database twice for the same request.

We create a client-server cache by calling the function `Eliom.Cscache.create` server-side. The server-side cache `cache` created by this function will be accessible client-side through an injection `~%cache`.

We implement a function `get_data` to fetch the data from the database. This function must have an implementation both server-side and client-side:

```ocaml
let%rpc get_data (id : int) : string Lwt.t = Db.get_message id
```

```ocaml
let%server cache : (int, string) Eliom.Cscache.t =
  Eliom.Cscache.create ()
```

### Reactive interface

Updating the interface when some data change is usually not straightforward. This is usually done by putting identifiers on elements to find them, and manually modifying page elements using low-level JS functions.

A very elegant solution to simplify this consists in using Functional Reactive Programming (FRP). In reactive programming, you define relations between different pieces of data once, and each update automatically produces the recomputation of all the dependent data. In Ocsigen we use the module [React](https://erratique.ch/software/react) combined with [ReactiveData](https://ocsigen.org/reactiveData/latest/ReactiveData/index.html), which extends `React` to deal with incremental updates in lists. Have a look at the documentation of the above modules if you are not familiar with FRP.

The module `Eliom.Shared` enables defining shared reactive signals server-side. In order to do that, we use *shared values*, values defined both server-side and client-side. The module `Eliom.Content.Html.R`, available on both sides, enables constructing HTML5 elements that get updated automatically based on the signals of `Eliom.Shared`. The modules `Eliom.Shared.React` and `Eliom.Shared.ReactiveData` implement interfaces very similar to `React` and `ReactiveData`, but operate on shared signals.

### Implementation of the reactive interface

`display_message` now needs to be implemented in a shared fashion and take its data from the cache. In order to do that, we call `Eliom.Cscache.find cache get_data key` from either side to get the value associated to `key`. If the value is not present in the cache, it will be fetched using the function `get_data` and added to the cache.

```ocaml
let%shared display_message id =
  let* msg = Eliom.Cscache.find ~%cache get_data id in
  Lwt.return (li [txt msg])
```
This function is shared, and uses `let*` and the HTML functions on both sides: replace `open%server` by `open%shared` in the two lines at the beginning of the file.

The function `display_messages` now creates a reactive list of message identifiers, and maps page content from this reactive value using module `Eliom.Shared.ReactiveData`. Note that `rmessages` is a pair: the first element is the reactive list, the second element is a handle, used to modify the list.

```ocaml
let%server display_messages () =
  let* messages = Db.get_messages () in
  let rmessages = Eliom.Shared.ReactiveData.RList.create messages in
  let* content =
    Eliom.Shared.ReactiveData.RList.Lwt.map_p
      [%shared display_message ]
      (fst rmessages)
  in
  Lwt.return (Eliom.Content.Html.R.ul content)
```

## Notifications

We now want to be notified when a message has been added. To do that easily, we use the module `Os.Notif` from Ocsigen Start.

We first define a notification module for the type of data we want clients to be able to listen on (here the lists of message identifiers):

```ocaml
[%%server
module Forum_notif = Os.Notif.Make_Simple (struct
  type key = unit
  type notification = int
end)
]
```
`key` is the type of the identifier of the data we want to listen on. In our case, there is a single message list (thus `unit` suffices as the identifier since we don't need to be specific).

`notification` is the type of the notifications to send. Here: the identifier of the new message to be added in the list.

We define a function to handle notifications. It adds the new identifier in the reactive list of messages:

```ocaml
let%client handle_notif_message_list rmessages (_, msgid) =
  Eliom.Shared.ReactiveData.RList.cons msgid (snd rmessages)
```
We notify the server that we are listening on this piece of data by calling `Forum_notif.listen` (server-side). Notifications are received client-side through a `React` event `Forum_notif.client_ev ()`. We map this event to the function `handle_notif_message_list`, meaning that we will execute this function when this event happens.

React keeps the events that depend on another one through weak references: if nothing else references the mapped event, it can be garbage collected, and the notifications stop. We attach it to the list with `Eliom.Lib.Dom_reference.retain`, so that it lives as long as the list:

```ocaml
let%server display_messages () =
  Forum_notif.listen ();
  let* messages = Db.get_messages () in
  let rmessages = Eliom.Shared.ReactiveData.RList.create messages in
  let* content =
    Eliom.Shared.ReactiveData.RList.Lwt.map_p
      [%shared display_message ]
      (fst rmessages)
  in
  let ul = Eliom.Content.Html.R.ul content in
  ignore [%client
    (Eliom.Lib.Dom_reference.retain
       (Eliom.Content.Html.To_dom.of_ul ~%ul)
       ~keep:
         (React.E.map (handle_notif_message_list ~%rmessages)
            ~%(Forum_notif.client_ev () : (unit * int) Eliom.Eliom_react.Down.t))
     : unit)
  ];
  Lwt.return ul
```
When we add a message, we notify all the clients listening on this piece of data:

```ocaml
let%rpc add_message myid (value : string) : unit Lwt.t =
   let* id = Db.add_message value in
   Forum_notif.notify () id;
   Lwt.return ()
```
The program is now fully functional, you can now test it\! You should see the messages being added without the need to reload the page, even if messages are added by another user\! Try with several browser windows.

## More information on cache and client-server reactive data

In this section we will demonstrate additional Eliom functionality for client-server programming by implementing some new features in our forum:

- Multi-page forum
- Client-side spinner while loading data

### Multi-page forum

We now want a forum with several pages, located at URLs `http://localhost:8080/`*i*, where *i* represents the `forumid` as an integer.

#### Services

In the file `tutoreact_services.eliom`, we define the new following service:

```ocaml
let%server forum_service =
  Eliom.Service.create
    ~path:(Eliom.Service.Path [""])
    ~meth:(Eliom.Service.Get
            (Eliom.Parameter.(suffix (int "i"))))
    ()
```
In the file `tutoreact_services.eliomi`, we declare it on the server side:

```ocaml
val%server forum_service
  : ( int
    , unit
    , Eliom.Service.get
    , Eliom.Service.att
    , Eliom.Service.non_co
    , Eliom.Service.non_ext
    , Eliom.Service.reg
    , [`WithSuffix]
    , [`One of int] Eliom.Parameter.param_name
    , unit
    , Eliom.Service.non_ocaml )
    Eliom.Service.t
```
In the file `tutoreact_handlers.eliom`, we define the handler we will associate to our new service:

```ocaml
let%server forum_service_handler userid_o forumid () =
  let* content = Tutoreact_messages.display userid_o forumid in
  Tutoreact_container.page userid_o content
```
In the file `tutoreact_handlers.eliomi`, we declare it on the server side:

```ocaml
val%server forum_service_handler
  :  Os.Types.User.id option
  -> int
  -> unit
  -> Os.Page.content Lwt.t
```
In the file `tutoreact.eliom`, we register our handler to our new service in the `let%server () = ...` block where we registered `main_service`:

```ocaml
  Tutoreact_base.App.register ~service:Tutoreact_services.forum_service
    (Tutoreact_page.Opt.connected_page Tutoreact_handlers.forum_service_handler)
```
Since we have a new parameter `forumid`, we need to take it into consideration in many places.

In the file `tutoreact_messages.eliom`, the functions `display_messages` and `display` take it as a new parameter, and `display` passes it to `display_messages`:

```ocaml
let%server display_messages forumid =
  ...
```

```ocaml
let%server display userid_o forumid =
  let* messages = display_messages forumid in
  ...
```
In the file `tutoreact_handlers.eliom`, update the code of `main_service_handler`:

```ocaml
let%server main_service_handler forumid userid_o () () =
  let* content = Tutoreact_messages.display userid_o forumid in
  Tutoreact_container.page userid_o content
```
In the file `tutoreact_handlers.eliomi`, update its signature:

```ocaml
val main_service_handler
  :  int
  -> Os.Types.User.id option
  -> unit
  -> unit
  -> Os.Page.content Lwt.t
```
In the file `tutoreact.eliom`, in the `main_service`, we have to specify the forumid of the forum we want to reach when we arrive in our application. We will take 0 for instance and give it as the parameter of `main_service_handler`. We update the registration of `main_service`:

```ocaml
  Tutoreact_base.App.register
    ~service:Os.Services.main_service
    (Tutoreact_page.Opt.connected_page
    (Tutoreact_handlers.main_service_handler 0));
```

#### Db

The functions `Db.get_messages` and `Db.add_message` now take the forum identifier:

```ocaml
[%%server
module Db = struct

  let db = Ocsipersist.Polymorphic.open_table "messages"

  let dbf = Ocsipersist.Polymorphic.open_table "forums"

  let last_key =
    Eliom.Reference.eref
      ~persistent:("index", [%json: int])
      ~scope:Eliom.Common.global_scope (-1)

  let get_message id =
    let* db = db in
    Ocsipersist.Polymorphic.find db (string_of_int id)

  let get_messages forumid =
    let* dbf = dbf in
    Lwt.catch
      (fun () -> Ocsipersist.Polymorphic.find dbf (string_of_int forumid))
      (function Not_found -> Lwt.return [] | exn -> Lwt.reraise exn)

  let lock = Lwt_mutex.create ()

  let add_message forumid v =
    Lwt_mutex.with_lock lock (fun () ->
      let* index = Eliom.Reference.get last_key in
      let index = index + 1 in
      let* () = Eliom.Reference.set last_key index in
      let* db = db in
      let* () = Ocsipersist.Polymorphic.add db (string_of_int index) v in
      let* l = get_messages forumid in
      let* dbf = dbf in
      let* () =
        Ocsipersist.Polymorphic.add dbf (string_of_int forumid) (index :: l)
      in
      Lwt.return index)

end
]
```

#### Sending the forum identifier

The RPC `add_message` now takes the forum identifier as a new parameter:

```ocaml
let%rpc add_message myid (forumid : int) (value : string) : unit Lwt.t =
   let* id = Db.add_message forumid value in
   Forum_notif.notify () id;
   Lwt.return ()
```
In the function `display`, in the client section:

```ocaml
  ...
  add_message ~%forumid value
...
```

#### Cache of forum message identifiers

We must send the notifications only to the clients listening on the same forum.

We will create a new client-server cache to keep the reactive list of message identifiers for each forums:

```ocaml
let%server forumcache :
  (int,
   int Eliom.Shared.ReactiveData.RList.t *
   int Eliom.Shared.ReactiveData.RList.handle) Eliom.Cscache.t =
  Eliom.Cscache.create ()
```
We will now implement the equivalent of `get_data` for this new cache.

**Be very careful:**

In `get_data_forum`, we must find the reactive list of messages in the new cache (if it exists) instead of creating a new one\! Otherwise you will have several reactive data for the same forum and the page updates will fail\!

To do that, we provide an optional argument `?default` to the function `Eliom.Shared.ReactiveData.RList.create`, a client value (optionally) containing the current reactive list. If it does not exist in the cache, a new one will be created like previously:

```ocaml
let%rpc get_data_forum (forumid : int) : _ Lwt.t =
  let* messages = Db.get_messages forumid in
  let default = [%client
    ((try Some (Eliom.Cscache.find_if_ready ~%forumcache ~%forumid)
      with _ -> None)
     : 'a option)
  ] in
  Lwt.return (Eliom.Shared.ReactiveData.RList.create ~default messages)
```
`display_messages` now takes the reactive list from the cache:

```ocaml
let%server display_messages forumid =
  Forum_notif.listen ();
  let* rmessages =
    Eliom.Cscache.find forumcache get_data_forum forumid
  in
  ...
```

#### Notifications dependent on forum ID

Since we now want to be specific about the data we want to listen to, the unit parameter we defined can't be used anymore. Indeed, notifications now depend on the identifier. We want to receive notifications only for the forums present in the client-side cache of forums. Therefore, we just change the type `key` of module `Forum_notif` to use an integer (instead of `unit`):

```ocaml
[%%server
module Forum_notif = Os.Notif.Make_Simple (struct
  type key = int
  type notification = int
end)
]
```
The function `Forum_notif.notify` used in the function `add_message` now takes the `forumid` parameter.

```ocaml
let%rpc add_message ... =
  ...
  Forum_notif.notify forumid id;
  ...
```
In the function `display_messages`, we need to take care of the `forumid` parameter and the type annotation of `client_ev`:

```ocaml
let%server display_messages forumid =
  Forum_notif.listen (forumid : int);
  ...
  ~%(Forum_notif.client_ev () : (int * int) Eliom.Eliom_react.Down.t))
  ...
```
We annotate the type of `forumid` in the call of the function `listen` to help the typing system.

The function `handle_notif_message_list` now takes the reactive list `rmessages` from the cache, therefore we no longer need it as a parameter:

```ocaml
let%client handle_notif_message_list (forumid, msgid) =
  try
    let rmessages = Eliom.Cscache.find_if_ready ~%forumcache forumid in
    Eliom.Shared.ReactiveData.RList.cons msgid (snd rmessages)
  with Not_found | Eliom.Cscache.Not_ready -> ()
```
In the function `display_messages`, do not forget to remove the injection of `rmessages` in the call of `handle_notif_message_list` in the client section:

```ocaml
...
(React.E.map handle_notif_message_list
...
```

### Display a spinner while loading the messages

Retrieving messages from server can take time. To display a spinner while loading the messages when you send them, replace the function `display_message` by:

```ocaml
let%shared display_message id =
  let th =
    let* msg = Eliom.Cscache.find ~%cache get_data id in
    Lwt.return [div [txt msg]]
  in
  let* v = Ot.Spinner.with_spinner th in
  Lwt.return (li [v])
```
To simulate network latency, you can add a `Lwt_unix.sleep` in the RPC `get_data`, which runs on the server.

```ocaml
let%rpc get_data (id : int) : string Lwt.t =
  let* () = Lwt_unix.sleep 2.0 in
  Db.get_message id
```
The spinner is displayed only when the page is updated on the client side: on the server side, `with_spinner` waits for the message before sending the page.

## The full code (`tutoreact_messages.eliom`):

```ocaml
open%shared Eliom.Content.Html.D
open%shared Lwt.Syntax
```

```ocaml
[%%server
module Db = struct
  let db = Ocsipersist.Polymorphic.open_table "messages"
  let dbf = Ocsipersist.Polymorphic.open_table "forums"

  let last_key =
    Eliom.Reference.eref
      ~persistent:("index", [%json: int])
      ~scope:Eliom.Common.global_scope (-1)

  let get_message id =
    let* db = db in
    Ocsipersist.Polymorphic.find db (string_of_int id)

  let get_messages forumid =
    let* dbf = dbf in
    Lwt.catch
      (fun () -> Ocsipersist.Polymorphic.find dbf (string_of_int forumid))
      (function Not_found -> Lwt.return [] | exn -> Lwt.reraise exn)

  let lock = Lwt_mutex.create ()

  let add_message forumid v =
    Lwt_mutex.with_lock lock (fun () ->
      let* index = Eliom.Reference.get last_key in
      let index = index + 1 in
      let* () = Eliom.Reference.set last_key index in
      let* db = db in
      let* () = Ocsipersist.Polymorphic.add db (string_of_int index) v in
      let* l = get_messages forumid in
      let* dbf = dbf in
      let* () =
        Ocsipersist.Polymorphic.add dbf (string_of_int forumid) (index :: l)
      in
      Lwt.return index)

end

module Forum_notif = Os.Notif.Make_Simple (struct
  type key = int
  type notification = int
end)
]
```

```ocaml
let%rpc add_message myid (forumid : int) (value : string) : unit Lwt.t =
   let* id = Db.add_message forumid value in
   Forum_notif.notify forumid (id : int);
   Lwt.return ()
```

```ocaml
let%server cache : (int, string) Eliom.Cscache.t = Eliom.Cscache.create ()

let%server forumcache :
  (int,
   int Eliom.Shared.ReactiveData.RList.t *
   int Eliom.Shared.ReactiveData.RList.handle) Eliom.Cscache.t =
  Eliom.Cscache.create ()
```

```ocaml
let%rpc get_data (id : int) : string Lwt.t =
  let* () = Lwt_unix.sleep 2.0 in
  Db.get_message id
```

```ocaml
let%rpc get_data_forum (forumid : int) : _ Lwt.t =
  let* messages = Db.get_messages forumid in
  let default = [%client
    (try
       Some (Eliom.Cscache.find_if_ready ~%forumcache ~%forumid)
     with _ ->
       None
       : 'a option)
  ] in
  Lwt.return (Eliom.Shared.ReactiveData.RList.create ~default messages)
```

```ocaml
let%shared display_message id =
  let th =
    let* msg = Eliom.Cscache.find ~%cache get_data id in
    Lwt.return [div [txt msg]]
  in
  let* v = Ot.Spinner.with_spinner th in
  Lwt.return (li [v])
```

```ocaml
let%client handle_notif_message_list (forumid, msgid) =
  try
    let rmessages = Eliom.Cscache.find_if_ready ~%forumcache forumid in
    Eliom.Shared.ReactiveData.RList.cons msgid (snd rmessages)
  with Not_found | Eliom.Cscache.Not_ready -> ()
```

```ocaml
let%server display_messages forumid =
  Forum_notif.listen (forumid : int);
  let* rmessages =
    Eliom.Cscache.find forumcache get_data_forum forumid
  in
  let* content =
    Eliom.Shared.ReactiveData.RList.Lwt.map_p
      [%shared display_message]
      (fst rmessages)
  in
  let ul = Eliom.Content.Html.R.ul content in
  ignore [%client
    (Eliom.Lib.Dom_reference.retain
       (Eliom.Content.Html.To_dom.of_ul ~%ul)
       ~keep:
         (React.E.map handle_notif_message_list
            ~%(Forum_notif.client_ev () : (int * int) Eliom.Eliom_react.Down.t))
     : unit)
  ];
  Lwt.return ul

let%server display userid_o forumid =
  let* messages = display_messages forumid in
  let l =
    match userid_o with
    | None -> []
    | _ ->
        let inp =
          Raw.input ~a:[a_input_type `Text; a_style "border-style:solid"] ()
        in
        let _ =
          [%client
            (let open Js_of_ocaml_lwt.Lwt_js_events in
             let inp = Eliom.Content.Html.To_dom.of_input ~%inp in
             async (fun () ->
                 changes inp (fun _ _ ->
                     let value = Js_of_ocaml.Js.to_string inp##.value in
                     inp##.value := Js_of_ocaml.Js.string "";
                     add_message ~%forumid value))
              : unit)]
        in
        [inp]
  in
  Lwt.return (messages :: l)
```
