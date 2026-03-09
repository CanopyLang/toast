# canopy/toast

Accessible toast notification system for Canopy applications.

## Features

- **Queue management**: Multiple toasts with configurable `maxVisible` limit and overflow queuing
- **Auto-dismiss timers**: Configurable per-toast duration with hover-to-pause support
- **Transition states**: `Entering`, `Active`, `Exiting` states with `data-state` attributes for CSS animations
- **ARIA live regions**: Separate polite (Info/Success/Warning) and assertive (Error) regions for screen readers
- **Action buttons**: Optional action buttons within toasts (e.g., "Undo")
- **Promise-style updates**: Update toast content after creation via `updateToast`
- **Custom rendering**: `viewCustom` for fully custom toast rendering with data attributes
- **WCAG 2.2.1 compliance**: Error toasts default to no auto-dismiss

## Install

```
canopy install canopy/toast
```

## Quick Start

```canopy
import Toast
import Toast.Config as Config

type alias Model =
    { toasts : Toast.State
    }

type Msg
    = ToastMsg Toast.Msg

init : Model
init =
    { toasts = Toast.init Config.defaults
    }

update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        ToastMsg toastMsg ->
            let
                ( newToasts, _ ) = Toast.update toastMsg model.toasts
            in
            ( { model | toasts = newToasts }, Cmd.none )

view : Model -> Html.Html Msg
view model =
    Html.div []
        [ Toast.view ToastMsg model.toasts
        ]

subscriptions : Model -> Sub Msg
subscriptions model =
    Toast.subscriptions model.toasts ToastMsg
```

## Adding Toasts

```canopy
-- Simple toast with default duration
let ( newState, toastId ) =
    Toast.addSimple Toast.Success "Item saved!" model.toasts

-- Toast with custom options
let ( newState, toastId ) =
    Toast.add
        { severity = Toast.Error
        , message = "Connection lost"
        , duration = Nothing          -- No auto-dismiss for errors
        , actionLabel = Just "Retry"
        , dismissible = True
        }
        model.toasts
```

## Configuration

```canopy
import Toast.Config as Config exposing (Position(..))

customConfig : Config.Config
customConfig =
    Config.defaults
        |> Config.withPosition BottomCenter
        |> Config.withMaxVisible 3
        |> Config.withDefaultDuration 3000
        |> Config.withPauseOnHover True
```

## Styling

The component emits data attributes for CSS-driven styling and animation:

```css
[data-position="top-right"] {
    position: fixed;
    top: 1rem;
    right: 1rem;
    z-index: 9999;
}

[data-state="entering"] {
    animation: toast-in 300ms ease-out;
}

[data-state="exiting"] {
    animation: toast-out 200ms ease-in forwards;
}

[data-severity="error"] {
    border-left: 4px solid #e53e3e;
}

[data-severity="success"] {
    border-left: 4px solid #38a169;
}
```

## Custom Rendering

```canopy
Toast.viewCustom ToastMsg
    (\toastId severity message transition attrs ->
        Html.div attrs
            [ Html.text message ]
    )
    model.toasts
```

## License

BSD-3-Clause
