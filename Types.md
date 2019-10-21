# Types
## Types
### std_logic
`std_logic` is a type that contains just 1 bit (`1` or `0`).

To assign a static value to a `std_logic` you need to use a `'`.

```vhdl
signal bit : std_logic := '1';

pAssignBit : process
begin
    bit <= '0';
end process;

```

### std_logic_vector

`std_logic_vector` is a type that contains multiple bits (`1` or `0`).

To assign a static value to a `std_logic_vector` you need to use a `"`.

A `std_logic_vector` also needs a size this can be done by using the following format:

`<Upper Bound> downto <Lower Bound>` or `<Lower bound> to <Upper Bound>`

We mostly use the format with `downto`

```vhdl
signal bits : std_logic_vector(3 downto 0) := '1';

pAssignBit : process
begin
    bit <= '0';
end process;

```

### unsigned & signed

### integer


## Type Conversions