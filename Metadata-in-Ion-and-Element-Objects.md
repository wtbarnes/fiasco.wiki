`Ion` and `Element` objects represent discrete items or logical groupings of those items in the CHIANTI database. They are denoted by a couple of specific pieces of metadata.

* `Ion`
  - atomic symbol, e.g. 'Fe'
  - atomic number, e.g. 26
  - element name, e.g. 'iron'
  - charge state, e.g. 18 for 'Fe 18+' or 'Fe XIX'
  - ionization stage, e.g. 19 for 'Fe XIX' (1 corresponds to 'Fe 0+')
  - raw input name (used internally for database access), e.g. 'fe_19' for 'Fe 18+' or 'Fe XIX'
* `Element`
  - atomic symbol, e.g. 'Fe'
  - atomic number, e.g. 26
  - element name, e.g. 'iron'

This can all be done with the `plasmapy.atomic` module which includes conversions between symbols and atomic numbers. 

## Instantiating Ion Objects
Need a simple but flexible way of creating Ion objects. Currently, this is done using the format '{atomic symbol}_{ionization_stage}', where atomic symbol is lowercase. 