# Server-side website programming guide

While Eliom is well known for its unique client-server programming model, it is also perfectly suited to programming more traditional websites. This page describes how you can generate Web pages in OCaml, and handle links, forms, page parameters, sessions, etc. You will see that you can get very quickly a working Web site without having to learn innovative concepts and this might be enough for your needs.

You will then learn how Eliom is simplifying the programming of very common behaviours by introducing innovative concepts like scoped sessions or continuation-based Web programming.

Programming with Eliom will make your website ready for future evolutions by allowing you to introduce progressively client-side features like event handlers, fully in OCaml. You will even be able to turn your website into a [distributed client-server Web app](./basics.md), and even a mobile app if needed in the future, without having to rewrite anything.

## OCaml

This programming guide assumes you know the *OCaml* language. Many resources and books are available online.

## Lwt

*Lwt* is a concurrent programming library for OCaml, initially written by Jérôme Vouillon in 2001 for the [Unison](https://github.com/bcpierce00/unison) file synchronizer. It provides an alternative to the more usual preemptive threads approach for programming concurrent applications, that avoids most problems of concurrent data access and deadlocks. It is used by Ocsigen Server and Eliom and has now become one of the standard ways to implement concurrent applications in OCaml. All your Web sites must be written in Lwt-compatible way\!

### How it works

Instead of calling blocking functions, like `Unix.sleep` or `Unix.read`, that could block the entire program, replace them by their cooperative counterparts (`Lwt_unix.sleep`, `Lwt_unix.read`, etc.). Instead of taking time to execute, they always return immediately a *promise* of the result, of type `'a Lwt.t`. This type is abstract, and the only way to use the result is to *bind* a function to the promise. `Lwt.bind p f` means: "when promise `p` is completed, give its result to function `f`".

After `open Lwt.Syntax`, syntax `let* x = p in e` is equivalent to `Lwt.bind p (fun x -> e)` and makes it very natural to sequentialize computations without blocking the rest of the program.

To learn Lwt, read this [short tutorial](./lwt.md), or its `user manual`.

## Ocsigen Server: A full featured extensible Web server in OCaml

 Ocsigen Server can be used either as a library, linked into your own executable, or with the `ocsigenserver` command, which takes its configuration from a file and loads the code of your sites dynamically.

Extensions add features to the server. For example, Staticmod makes it possible to serve static files, Deflatemod to compress the output, Redirectmod to configure redirections etc.

Install Ocsigen Server with:

```
opam install ocsigenserver
```

### Use as a library

Let's create a new OCaml project with Dune:

```
dune init project mysite
```
To include a Web server in your OCaml program, just add package `ocsigenserver` to your Dune file, together with all the extensions you need. For example, modify file `bin/dune` like this:

```
(executable
 (public_name mysite)
 (name main)
 (libraries
  ocsigenserver
  ocsigenserver.ext.staticmod))
```
The following command will launch a server, serving static files from directory `static`:

```ocaml
let () = 
  Ocsigen.Server.start [ Ocsigen.Server.host [Staticmod.run ~dir:"static" ()]]
```
Put this in file `bin/main.ml`, and run `dune exec mysite`.

By default, the server runs on port 8080\. Create a `static` directory with some files and try to fetch them using your Web browser. The server warns that it cannot create its command pipe, in a directory of its installation: you can ignore this warning, or give a path with the `~command_pipe` parameter of `Ocsigen.Server.start` (as in the example below).

### Use the `ocsigenserver` command

Alternatively, you can run command `ocsigenserver` with a configuration file:

```
ocsigenserver -c mysite.conf
```
The following configuration file corresponds to the program above:

```
<ocsigen>
  <server>
    <port>8080</port>
    <extension findlib-package="ocsigenserver.ext.staticmod"/>
    <host>
      <static dir="static" />
    </host>
  </server>
</ocsigen>
```

## Eliom: Services

 The following code shows how to create a service that answers for requests at URL `http://.../aaa/bbb`, by invoking an OCaml function `f` of type:

```ocaml

 f : (string * string) list -> unit -> string Lwt.t

```
Function `f` generates HTML as a string, taking as first argument the list of URL parameters (GET parameters), and as second argument the list of POST parameters (here none).

```ocaml

let f _ () =
  Lwt.return "<html><head><title>Hello world</title></head><body>Welcome</body></html>"

let myservice =
  Eliom.Service.create
    ~path:(Eliom.Service.Path ["aaa"; "bbb"])
    ~meth:(Eliom.Service.Get Eliom.Parameter.any)
    ()

let () =
  Eliom.Registration.Html_text.register
    ~service:myservice
    f
```
`Eliom.Service.Get Eliom.Parameter.any` means that the service uses the GET HTTP method and takes any GET parameter. The first parameter of function `f` is an association list of GET parameters.

Module `Eliom.Registration.Html_text` is used to register a service sending HTML as strings. But we recommend to use typed HTML instead (see below).

## Compiling

In this section, we will show how to compile and run a *server-side only* Web site by creating your project manually.

### Build your own executable

This section shows how to build your own executable, with Ocsigen Server linked in as a library, without a configuration file.

Run the following commands in a directory other than the one of the `mysite` project created above (`dune init` would add files to it):

```
opam install ocsipersist-sqlite-config eliom
dune init project --kind=executable mysite
cd mysite
```
Create the directories we will use for data (logs, etc.):

```
mkdir -p local/var/log/mysite
mkdir -p local/var/data/mysite
mkdir -p local/var/run
```
Add libraries `ocsipersist-sqlite`, `eliom.server` and `ocsigenserver.ext.staticmod` to the `libraries` field of file `bin/dune`.

Replace the content of file `bin/main.ml` by the definition and registration of service `myservice`, followed by these lines. `Ocsipersist_settings.set_db_file` gives the SQLite file where Eliom keeps its persistent data, as `<database file="..."/>` does in a configuration file:

```ocaml
let () =
  Ocsipersist_settings.set_db_file "local/var/data/mysite/ocsidb";
  Ocsigen.Server.start
    ~command_pipe:"local/var/run/mysite-cmd"
    ~logdir:"local/var/log/mysite"
    ~default_charset:(Some "utf-8")
    [
      Ocsigen.Server.host
       [ Staticmod.run ~dir:"local/var/www/mysite" ()
       ; Eliom.App.run () ]
    ]
```
Build and execute the program with:

```
dune exec mysite
```
Open URL `http://localhost:8080/aaa/bbb` with your browser.

### Load your site with the `ocsigenserver` command

Alternatively, you can compile your site as an *Eliom module* (an OCaml library containing your services), and have the `ocsigenserver` command load it dynamically, as specified in a configuration file. Again, start from a new directory:

```
opam install ocsipersist-sqlite-config eliom
dune init project --kind=lib mysite
cd mysite
```
Add `(libraries eliom.server)` into file `lib/dune`.

Create the directories we will use for data (logs, etc.):

```
mkdir -p local/var/log/mysite
mkdir -p local/var/data/mysite
mkdir -p local/var/run
```
Create your `.ml` files in directory `lib`. For example, copy the definition and registration of service `myservice` above.

Compile the library:

```
dune build ./lib
```
A plain `dune build` would also build the test executable that `dune init` created in directory `test`, and fail: `eliom.server` uses the virtual library `ocsipersist`, and an executable must link an implementation of it (such as `ocsipersist-sqlite`). Here, `ocsigenserver` loads the backend given in the configuration file instead. If you do not need this test, remove directory `test`, and `dune build` then works.

Create a configuration file `mysite.conf` with this content on your project root directory:

```
<ocsigen>
  <server>
    <port>8080</port>

    <logdir>local/var/log/mysite</logdir>
    <charset>utf-8</charset>

    <commandpipe>local/var/run/mysite-cmd</commandpipe>
    <extension findlib-package="ocsigenserver.ext.staticmod"/>
    <extension findlib-package="ocsipersist-sqlite-config">
      <database file="local/var/data/mysite/ocsidb"/>
    </extension>
    <extension findlib-package="eliom.server"/>
    <host hostfilter="*">
      <static dir="local/var/www/mysite" />
      <eliommodule module="_build/default/lib/mysite.cma" />
      <eliom/>
    </host>
  </server>
</ocsigen>
```
Launch the application:

```
ocsigenserver -c mysite.conf
```
Open URL `http://localhost:8080/aaa/bbb` with your browser.

## TyXML: typing HTML

TyXML statically checks that your OCaml functions will never generate wrong HTML. For example a program that could generate a paragraph containing another paragraph will be rejected at compile time.

Example of use:

```ocaml
let open Eliom.Content.Html.F in
html
  (head (title (txt "Ex")) [])
  (body [h1 ~a:[a_id "toto"; a_class ["blah"; "blih"]]
           [txt "Hallo!"]])
```

### How it works

TyXML builds the page as an OCaml data-structure using a construction function for each HTML tag. These functions take as parameters and return nodes of type `'a elt` where `'a` is a polymorphic variant type added in the module signature to constrain usage (phantom type).

### Example of typing error

```ocaml
p [p [txt "Aïe"]]
   ^^^^^^^^^^^^^
Error: This expression has type
         ([> Html_types.p ] as 'a) Eliom.Content.Html.F.elt =
           'a Eliom.Content.Html.elt
       but an expression was expected of type
         ([< Html_types.p_content_fun ] as 'b) Eliom.Content.Html.F.elt =
           'b Eliom.Content.Html.elt
       Type 'a = [> `P ] is not compatible with type
         'b =
           [< `A of Html_types.phrasing_without_interactive
            | `Abbr
            | `Audio of Html_types.phrasing_without_media
            ...
            | `Output
            | `PCDATA
            | `Progress
            | `Q
            ...
            | `Wbr ]
       The second variant type does not allow tag(s) `P
```
Read more about TyXML in this [short tutorial](./html.md) or in its `user manual`.

## Eliom: Service returning typed HTML

To use typed HTML, just replace module `Eliom.Registration.Html_text` by `Eliom.Registration.Html`:

```ocaml

let f _ () =
  Lwt.return
    Eliom.Content.Html.F.(html (head (title (txt "")) [])
                               (body [h1 [txt "Hello"]]))

let myservice =
  Eliom.Service.create
    ~path:(Eliom.Service.Path ["aaa"; "bbb"])
    ~meth:(Eliom.Service.Get Eliom.Parameter.any)
    ()

let () =
  Eliom.Registration.Html.register
    ~service:myservice
    f
```

### Outputs

Services can return a typed HTML page as in the example above, but also any other kind of result. To choose the return type, use the register function from the corresponding submodule of `Eliom.Registration`:

| --- | --- |
| `Html` | Services returning typed HTML pages |
| `Html_text` | Services returning untyped HTML pages as strings |
| `App` | Apply this functor to generate registration functions for services belonging to an Eliom client/server application. These services also return typed HTML pages, but Eliom will automatically add the client-side program as a JS file, and all the data needed (values of all injections, etc.) |
| `Flow5` | Services returning portions of HTML pages. |
| `Action` | Services performing actions (server side effects) with or without reloading the page (e.g. login, logout, payment, modification of user information...) |
| `File` | Serve files from the server hard drive |
| `Ocaml` | Services returning OCaml values to be sent to a client side OCaml program (this kind of services is used as low level interface for the remote procedure calls of client-server apps) |
| `String` | Services returning any OCaml string (array of byte) |
| `Redirection` | Services returning an HTTP redirection to another service |
| `Any` | To be used to make the service choose what it sends. Call function `send` from the corresponding module to choose the output. |
| `Customize` | Apply this functor to define your own registration module |

## Eliom: Typing page parameters

Instead of taking GET parameters as an untyped `(string * string) list` association list, you can ask Eliom to decode and check parameter types automatically.

For example, the following code defines a service at URL `/foo`, that will use GET HTTP method, and take one parameter of type `string`, named `s`, and one of type `int`, named `i`.

```ocaml
let myservice =
  Eliom.Service.create
    ~path:(Eliom.Service.Path ["foo"])
    ~meth:(Eliom.Service.Get (Eliom.Parameter.(string "s" ** int "i")))
    ()
```
Then register an OCaml function as handler on this service:

```ocaml
let () =
  Eliom.Registration.Html.register ~service:myservice
    (fun (name, num) () ->
      Lwt.return
         Eliom.Content.Html.F.(html (head (title (txt "")) [])
                                    (body [h1 [txt (name ^ string_of_int num)]])))
```
The handler takes as first parameter the GET page parameters, typed according to the parameter specification given while creating the service. The second parameter is for POST parameters (see below).

Recompile your program, and go to URL `http://localhost:8080/foo?s=hello&i=22` to see the result.

### Parameters

Module `Eliom.Parameter` is used to describe the type of service parameters.

Examples:

```ocaml
Eliom.Parameter.(int "i" ** (string "s" ** bool "b"))
   (* /path?i=42&s=toto&b=on *)

Eliom.Parameter.(int "i" ** opt (string "s"))
   (* An integer named i, and an optional string named s *)

Eliom.Parameter.(int "i" ** any)
   (* An integer named i, and any other parameters, as an association list
      of type (string * string) list *)

Eliom.Parameter.(set string "s")
   (* /path?s=toto&s=titi&s=bobo *)

Eliom.Parameter.(list "l" (int "i"))
   (* /path?l.i[0]=11&l.i[1]=2&l.i[2]=42 *)

Eliom.Parameter.(suffix (int "year" ** int "month"))
   (* /path/2012/09 *)

Eliom.Parameter.(suffix_prod (int "year" ** int "month") (int "a"))
   (* /path/2012/09?a=4 *)

```

## Eliom: POST services

To define a service with POST parameters, just change the `~meth` parameter. For example the following example takes the same GET parameters as the service above, plus one POST parameter of type string, named "mypostparam".

```ocaml
~meth:(Eliom.Service.Post (Eliom.Parameter.(string "s" ** int "i"),
                           Eliom.Parameter.string "mypostparam"))
```

## Eliom: Other kinds of services

The detailed explanation of services can be found in `Eliom's manual`. Here is a summary:

### Pathless services

Pathless services are not identified by the path in the URL, but by a name given as parameter, regardless of the path. Use this to make a functionality available from all pages (for example: log-in or log-out actions, add something in a shopping basket ...). The name can be specified manually using the `~name` optional parameter, otherwise, a random name is generated automatically. If you are programming a client-server Eliom app, you will often prefer remote procedure calls (`let%rpc`), which are implemented with pathless services.

```ocaml
let pathless_service =
  Eliom.Service.create
    ~name:"pathless_example"
    ~path:Eliom.Service.No_path
    ~meth:(Eliom.Service.Get (Eliom.Parameter.(int "i")))
    ()
```
More information `in the manual`.

### Attached services

It is also possible to create services identified by both a path and a special parameter, using functions `Eliom.Service.create_attached_get` or `Eliom.Service.create_attached_post`. They take a regular service (with a path) as parameter (`~fallback`).

It is also possible to attach an existing pathless service to the URL of another service, with function `Eliom.Service.attach`. This allows for example to create a link towards a pathless service, but on another path.

### External services

Use `Eliom.Service.extern` to create links or forms towards external Web sites as if they were Eliom services.

### Predefined services

Use service `(Eliom.Service.static_dir ())` to create links towards static files (see example below for images).

Use service `Eliom.Service.reload_action` and its variants to create links or forms towards the current URL (reload the page). From a client section, you can also call `Os.Lib.reload` to reload the page without stopping the client-side program, or `Eliom.Client.exit_to ~service:Eliom.Service.reload_action () ()` to load it again from scratch and restart the client-side program.

`Full documentation about services`, [a tutorial about traditional service based Web programming](./interaction.md), API documentation of modules `Eliom.Service` and `Eliom.Registration`.

This example shows how to insert an image using `static_dir`:

```ocaml
img
  ~alt:"blip"
  ~src:(Eliom.Content.Html.F.make_uri
         ~service:(Eliom.Service.static_dir ())
         ["dir" ; "image.jpg"])
  ()
```

## Forms and links

Function `Eliom.Content.Html.F.a` creates typed links to services with their parameters. For example, if `home_service` expects no parameter and `other_service` expects a string and an optional int:

```ocaml
Eliom.Content.Html.F.a ~service:home_service [txt "Home"] ()
Eliom.Content.Html.F.a ~service:other_service [txt "Other"] ("hello", Some 4)
```
Module `Eliom.Content.Html.F` defines the form's elements with the usual typed interface from TyXML. Use this for example if you have a client side program and want to manipulate the form's content from client side functions (for example do a server function call with the form's elements' content).

In contrast, module `Eliom.Content.Html.F.Form` defines a typed interface for form elements. Use this if you program traditional server-side Web interaction (with or without client-side program). This will statically check that your forms match the services. For example, with the following service, which takes two POST parameters:

```ocaml
let connection_service =
  Eliom.Service.create
    ~path:Eliom.Service.No_path
    ~meth:(Eliom.Service.Post (Eliom.Parameter.unit,
                               Eliom.Parameter.(string "name" ** string "password")))
    ()
```
the following form sends the right parameters:

```ocaml
let open Eliom.Content.Html.F in
Form.post_form
 ~service:connection_service
   (fun (name, password) ->
     [fieldset
       [label ~a:[a_label_for "loginname"] [txt "Name: "];
        Form.input ~a:[a_id "loginname"] ~input_type:`Text ~name Form.string;
        br ();
        Form.input
          ~a:[a_placeholder "Password"]
          ~input_type:`Password
          ~name:password
          Form.string;
        br ();
        Form.input ~input_type:`Submit ~value:"Connect" Form.string
      ]]) ()

```
As you can see, function `Eliom.Content.Html.F.Form.post_form` is used to create a form sending parameters using the POST HTTP method (and similarly, `get_form` for GET method). It takes the service as first parameter, and a function that will generate the form. This function takes the names of the GET or POST parameters as arguments.

Form elements (like inputs) are also built from using the `Eliom.Content.Html.F.Form` module. They take the names as parameters, and a last parameter (like `Form.int` or `Form.string`) to match the expected type.

## Sessions

Session data is saved on server side in *Eliom references*.

The following Eliom reference will count the number of visits of a user on a page:

```ocaml
let count_ref =
  Eliom.Reference.eref
    ~scope:Eliom.Common.default_session_scope
    0 (* default value for everyone *)
```
And somewhere in your service handler, increment the counter:

```ocaml
let* count = Eliom.Reference.get count_ref in
let* () = Eliom.Reference.set count_ref (count + 1) in
...
```
With function `Eliom.Reference.eref_from_fun`, you can create Eliom references without initial value. The initial value is computed for the session the first time you use it.

An Eliom reference can be persistent (value saved on hard drive) or volatile (in memory).

### Scopes

Sessions are relative to a browser, and implemented using browser cookies. But Eliom allows to create Eliom references with other *scopes* than session:

| --- | --- |
| `global_scope` | Global value for all the Web server |
| `site_scope` | Global value for the Eliom app in that subsite of the Web site |
| `default_group_scope` | Value for a group of sessions. For example Ocsigen Start defines a group of session for each user, making it possible to save server side data for all sessions of a user. |
| `default_session_scope` | The usual session data, based on browser cookies |
| `default_process_scope` | Server side data for a given client-side process (a tab of the browser or a mobile app). This is available only with a client-server Eliom app. |
Applications based on Ocsigen Start use these scopes for user management. Session or client process data are discarded when a user logs in or out. But Ocsigen Start also defines scopes `Os.Session.user_indep_session_scope` and `Os.Session.user_indep_process_scope` which remain even if a user logs in or out.

When session group is not set (for example the user is not connected), you can still use the group session scope: in that case, the group contains only one session.

## Browser events

 By default, event handlers on HTML elements are given as OCaml functions, but it works only if you have a client-server Eliom program. If not, you want to give a javascript expression (as a string) instead. To do that, use the attribute functions of module `Raw`. For example `Eliom.Content.Html.F.Raw.a_onclick` instead of `Eliom.Content.Html.F.a_onclick`.

Example:

```ocaml
Eliom.Content.Html.F.(button ~a:[Raw.a_onclick "alert(\"beep\");"] [txt "click"])
```

## Database access

You can use your favourite database library with Ocsigen. Ocsigen Start's template uses [PG'OCaml](https://github.com/darioteixeira/pgocaml) (typed queries for Postgresql using a PPX syntax extension).

Here is an example, taken from Ocsigen Start's demo:

```ocaml
let get () =
  full_transaction_block (fun dbh ->
    [%pgsql dbh "SELECT lastname FROM ocsigen_start.users"])
```

## Continuation-based Web programming

Eliom allows the dynamic creation of temporary services. This is equivalent to a programming pattern known as "continuation-based Web programming". While present in very few Web frameworks, it is a very powerful feature that can save you a lot of time when programming a server-side website. A typical use case is when you have a series of pages, each of which depending on the entries made on the previous pages, for example a multi-step train ticket booking.

Implementing that without continuation-based Web programming is tedious: you must store the data previously sent by the user and find a way to get it for each step of the interaction. It is not possible to save it as session data, as you want for example to be able to have several different interactions in different tabs of your browser, or to press the back button of your browser to go back in the past. This is known as "the back button problem".

With Eliom, you just need to create new temporary services especially for one user, that will depend on previous interaction with them. The form data will be recorded in the closure of the service handler function. In our example, you can implement a first page with a form (departure, destination, date, first name, last name ...). The form sends this data to another service. This second service will display a list of train tickets, each with a link to buy the ticket. Each of these links corresponds to a service that has been specifically created for this user and train, which will display the payment page for this ticket.

To implement temporary services, we usually use pathless or attached services (see above). To avoid a memory leak, you can make them temporary using optional parameters of the service creation function (`?max_use` or `?timeout`).

When such a service gives access to the data of one user, register it in the scope of the session, with `~scope:Eliom.Common.default_session_scope`: with the default scope (the whole site), anyone who knows its URL can use it.

## Internationalisation

[Ocsigen i18n](https://github.com/ocsigen/ocsigen-i18n) is an internationalisation library for your OCaml programs.

Create a .tsv file with, on each line, a key and the text in several languages, separated by tab characters:

```
welcome_message	Welcome everybody!	Bienvenue à tous !	Benvenuti a tutti !
```
and the `ocsigen-i18n` command (`ocsigen-i18n --languages en,fr,it < mysite_i18n.tsv > mysite_i18n.ml`) will automatically generate functions like this one:

```ocaml
module Tr = struct
  let welcome_message ?(lang = get_language ()) () () =
    match lang with
    | En -> "Welcome everybody!"
    | Fr -> "Bienvenue à tous !"
    | It -> "Benvenuti a tutti !"
end
```
Ocsigen i18n also defines a syntax extension to use these functions:

```ocaml
  Eliom.Content.Html.F.(h1 [txt [%i18n welcome_message]])
```
The generated `get_language` reads a global reference, shared by all the users of the site: give the language of the current user as argument `~lang` (`[%i18n welcome_message ~lang]`).

Ocsigen i18n offers many other features:

- With option `--eliom`, it generates HTML nodes for client-server Eliom apps (see the [client-server programming guide](./basics.md)),
- Text can be parametrizable, or contain holes (ex: `[%i18n welcome ~capitalize:true ~name:"William"]`)
- .tsv file can be split into several modules
Have a look at [its documentation](https://ocsigen.org/ocsigen-i18n/latest/) to see all its features, and see examples in [Ocsigen Start's template](https://github.com/ocsigen/os_template/blob/master/lib/demo_i18n.eliom).

## Ocsigen Server

*Ocsigen Server* is a full featured Web server.

It is now based on [Cohttp](https://github.com/mirage/ocaml-cohttp).

It has a powerful extension mechanism that makes it easy to plug your own OCaml modules for generating pages. Many extensions are already written:

- `Staticmod`: to serve static files.
- `Eliom`: to create reliable client/server Web applications or Web sites in OCaml using advanced high level concepts.
- `Extendconfiguration`: allows for more options in the configuration file.
- `Accesscontrol`: restricts access to the sites from the config file (to requests coming from a subnet, containing some headers, etc.).
- `Authbasic`: restricts access to the sites from the config file using Basic HTTP Authentication.
- `Cors`: handles Cross-Origin Resource Sharing headers.
- `Deflatemod`: used to compress data before sending it to the client.
- `Redirectmod`: sets redirections towards other Web sites from the configuration file.
- `Revproxy`: a reverse proxy for Ocsigen Server. It allows to ask another server to handle the request.
- `Rewritemod`: changes incoming requests before sending them to other extensions.
- `Outputfilter`: rewrites some parts of the output before sending it to the client.
- `Securityheaders`: adds security-related HTTP headers to the responses.
- `Userconf`: allows users to have their own configuration files.
Ocsigen Server has a `sophisticated configuration` file mechanism allowing complex configurations of sites.
