.. file-id: 60914
.. generated: 2025-11-06T03:45:12.425630Z

Directive Stress Suite
======================

.. figure:: /images/fig_85.png
    :align: center
    :width: 240px

    Test only.

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. figure:: /images/fig_11.png
    :align: left
    :width: 240px

    Performance case.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: bash

    echo hello
.. code-block:: python

    print('hello')
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 7

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 50%
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 9

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")

.. separator: 5

.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 75%
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 240px
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: /images/fig_24.png
    :align: left
    :width: 50%

    Test only.
.. code-block:: text

    console.log("hello")

.. separator: 3

.. figure:: /images/fig_52.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px
.. figure:: /images/fig_72.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_94.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.

.. separator: 9

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
