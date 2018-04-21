# Functions
A function is defined with the `Function` instruction, followed by a body and the block ended with the `End function` instruction.
The `Function` keyword can be followed by parameter names.
Within the scope of the function, the variables are accessible using the parameter value.
A function can return a single value though the use of the `Return` instruction and an argument.
When the `Return` instruction is called, then the remainder of the function body is skipped.

Keyword      | Argument 1 | Argument 2 | Argument 3 | ... 
-------------|------------|------------|------------|----
Function     | foo        | arg1       | arg2       | ...
Return       | $arg1
End function |

A function can be called 
## Calling a function

Keyword      | Argument 1 | Argument 2
-------------|------------|---------
Set          | <variable> | =foo


    public void function_NoReturnValue() {
        ExecuteInstructionLineEvent e = new ExecuteInstructionLineEvent("foo");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Return"),
                                        new ExecuteInstructionLineEvent("End function"),
                                        e));
        output.throwFirstException();
        assertEquals(null, e.getResult());
    }

    @Test
    public void function_ReturnValue() {
        ExecuteInstructionLineEvent e = new ExecuteInstructionLineEvent("foo");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Return", "bar"),
                                        new ExecuteInstructionLineEvent("End function"),
                                        e));
        output.throwFirstException();
        assertEquals("bar", e.getResult());
    }

    @Test
    public void function_InstructionAfterReturn() {
        GetVariableEvent e = new GetVariableEvent("var");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Return"),
                                        new ExecuteInstructionLineEvent("Set global", "var", "bar"),
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("foo"),
                                        e));
        output.throwFirstException();
        assertEquals(null, e.getValue());
    }

    @Test
    public void function_GlobalVariable() {
        GetVariableEvent e = new GetVariableEvent("var");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        e,
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("Set", "var", "bar"),
                                        new ExecuteInstructionLineEvent("foo")));
        output.throwFirstException();
        assertEquals("bar", e.getValue());
    }

    @Test
    public void function_SetGlobalFromWithinFunction() {
        GetVariableEvent e = new GetVariableEvent("var");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Set global", "var", "bar"),
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("foo"),
                                        e));
        output.throwFirstException();
        assertEquals("bar", e.getValue());
    }

    @Test(expected = VariableNotStoredException.class)
    public void function_OuterVariableOutOfScope() {
        GetVariableEvent e = new GetVariableEvent("var");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Set", "var", "bar"),
                                        new ExecuteInstructionLineEvent("bar"),
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("Function", "bar"),
                                        e,
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("foo")));
        output.throwFirstException();
        assertEquals(null, e.getValue());
    }

    @Test(expected = VariableNotStoredException.class)
    public void function_InnerVariableOutOfScope() {
        GetVariableEvent e = new GetVariableEvent("var");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Set", "var", "bar"),
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("foo"),
                                        e));
        output.throwFirstException();
    }

    @Test
    public void function_VariableInOfScope() {
        GetVariableEvent e = new GetVariableEvent("var");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo"),
                                        new ExecuteInstructionLineEvent("Set", "var", "bar"),
                                        e,
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("foo")));
        output.throwFirstException();
        assertEquals("bar", e.getValue());
    }

    @Test
    public void function_Argument() {
        GetVariableEvent e = new GetVariableEvent("symbol");
        executor.execute(new MemoryFeed(new ExecuteInstructionLineEvent("Function", "foo", "symbol"),
                                        e,
                                        new ExecuteInstructionLineEvent("End function"),
                                        new ExecuteInstructionLineEvent("foo", "value")));
        output.throwFirstException();
        assertEquals("value", e.getValue());
    }
}
