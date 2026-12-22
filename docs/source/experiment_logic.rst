Experiment Logic
================

After the connection table, a script calls :py:func:`start() <labscript.labscript.start>`, commands its outputs, and ends with :py:func:`stop() <labscript.labscript.stop>`. Each command takes the time, in seconds from the start of the shot, at which it happens.

With a single master and no wait monitor, ``start()`` returns zero. Previously
it included a delay even when there was no initial trigger pulse. Check any
pretriggers that relied on that delay. In particular, a shutter command that
would need to begin before its first legal output time now fails compilation.

With secondary pseudoclocks or a wait monitor, ``start()`` still returns a
delay for the initial triggers. Use an output's ``t0`` to set its first sample
explicitly. A later command leaves the output at its default until then.

A running time variable
-----------------------

Most scripts keep a variable, conventionally ``t``, for the current time, and move it forward as they go. Ramps return how long they take, so ``t`` can follow them::

    t = start()
    analog_out.constant(t, 0)
    t += 1e-3
    t += analog_out.ramp(t, duration=10e-3, initial=0, final=1, samplerate=1e5)
    digital_out.go_high(t)
    t += 5e-3
    stop(t)

Commands need not be given in time order: labscript sorts them. How times are rounded to the clock is described in :doc:`timing`.

Digital ramps
-------------

A digital output on a clock line that can ramp takes :py:meth:`customramp() <labscript.outputs.Output.customramp>`, whose function returns 0 or 1, or ``False`` or ``True``, and :py:meth:`pulse_sequence_ramp() <labscript.outputs.DigitalQuantity.pulse_sequence_ramp>`, which repeats a sequence of states. Both are inverted with an inverted output, as ``enable`` and ``disable`` are, unless ``invert`` says otherwise. Shutters and triggers refuse every ramp, ``repeat_pulse_sequence`` and ``pulse_sequence_ramp`` included: give them an instruction at each change instead.

Waits
-----

:py:func:`wait(label, t, timeout=5) <labscript.labscript.wait>` pauses every pseudoclock at ``t`` until an external trigger resumes them, or until ``timeout`` seconds have passed. A wait takes no time on the script's timeline: the commands after it run as though no time passed. ``wait`` returns the time the pseudoclocks need to resume, which a script adds to ``t`` before its next command.

Ending the shot
---------------

:py:func:`stop(t) <labscript.labscript.stop>` ends the shot at ``t`` and compiles it. Outputs hold their last values until then. ``t`` must be the time of each clock line's last instruction, or at least one minimum update interval of that clock line after it.

Secondary pseudoclocks
----------------------

A secondary pseudoclock starts when the master triggers it. Calling its ``set_initial_trigger_time(t)`` before :py:func:`start() <labscript.labscript.start>` delays that first trigger, so that its program need not cover the time before it is needed.
