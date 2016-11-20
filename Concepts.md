A state machine consists of states, a graph of possible event transitions and a list of events that trigger those transitions. This article covers how those concepts are mapped to C++ code in `afsm` library.

## `afsm` Code Structure

![afsm-classes-concept](https://cloud.githubusercontent.com/assets/2694027/20465009/d2997a4a-af64-11e6-9895-1c074fc20d62.png)

To define a state machine you need to derive your state machine definition from `::afsm::def::state_machine` template class, define `initial_state` type and define `transitions` type. To *use* the state machine you need to instantiate `::afsm::state_machine` template with the definition class as the first template parameter. Other template arguments are optional.

### State Machine

```c++
namespace afsm{ 
namespace def {
// State machine definition
template < typename T, typename ... Tags >
struct state_machine;
} /* namespace def */
// State machine instantiation
template < typename Def, typename Mutex, typename Observer, typename ObserverWrapper >
struct state_machine;

template < typename Def, typename FSM >
struct inner_state_machine;
} /* namespace afsm */
```

#### `::afsm::def::state_machine`

The purpose of this class is to provide type aliases for derived classes to easily define inner states and state transitions.

Template parameters:

Parameter | Description
---   | ---
`T`   | The type of state machine, e.g. `struct my_state_machine : ::afsm::def::state_machine<my_state_machine>`
`Tags`| State machine tags

Available tags:

Tag | Description
--- | ---
`::afsm::tags::has_history`   | The state or state machine has history and won't be cleared on exit
`::afsm::tags::common_base<>` | All states in this state machine should derive from common base (TODO)

Defined type aliases:

Type | Description | Alias For
---  | --- | ---
`transition_table` | A variadic template class for defining transitions  | `::afsm::def::transition_table`
`tr`               | Transition item                                     | `::afsm::def::transition`
`in`               | Internal transition item                            | `afsm::def::internal_transition`
`type_tuple`       | Variadic template class for a list of types         | `::psst::meta::type_tuple`
`none`             | A 'no type' placeholder                             | `::afsm::none`
`not_`             | Predicate inverter                                  | `::psst::meta::not_`
`and_`             | Join several conditions with AND                    | `::psst::meta::and_`
`or_`              | Join several conditions with OR                     | `::psst::meta::or_`

The class doesn't have any member functions.

#### `::afsm::state_machine`

Template parameters:

Parameter | Description | Default
--- | --- | ---
`T`               | State machine definition type | -
`Mutex`           | Mutex type used for locking event queues. Not needed when there is no concurrent access to state machines instances. | `::afsm::none`
`Observer`        | Type for observing state machine's events, transitions, etc. Useful for debugging | `::afsm::none`
`ObserverWrapper` | Template template parameter, a class for calling methods of the observer | `::afsm::detail::ObserverWrapper`

Member functions:

Function | Description
--- | ---
`template < typename Event > result_type process_event(Event&& evt)` | Process event

#### `::afsm::inner_state_machine`


### State

### Nested State Machine

### Transition

### Inner Transition

### Transition Action

### Transition Guard

