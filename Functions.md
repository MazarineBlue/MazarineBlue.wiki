
Keyword      | Argument 1 | Argument 2
-------------|------------|---------
Function     | foo        | argument
Return       | $argument 
End function |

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
