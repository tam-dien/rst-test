.. file-id: 69154
.. generated: 2025-11-06T03:45:14.393121Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 75%
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 1

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 120px
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 9

.. code-block:: yaml

    key: value
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%

.. separator: 4

.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 50%
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_40.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: /images/fig_89.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. code-block:: bash

    echo hello

.. separator: 6

.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_64.png
    :align: right
    :width: 240px

    Test only.
.. no_such::
    option1: value
   bad_indent_option: oops

