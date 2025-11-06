.. file-id: 13608
.. generated: 2025-11-06T03:45:03.425485Z

Directive Stress Suite
======================

.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. code-block:: yaml

    key: value

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: json

    { "k": "v" }
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")

.. separator: 3

.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. figure:: /images/fig_34.png
    :align: left
    :width: 480px

    Demo figure.
.. figure:: /images/fig_86.png
    :align: center
    :width: 50%

    Demo figure.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_48.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value
.. code-block:: rust

    fn main() { println!("hello"); }
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 480px
.. code-block:: python

    print('hello')
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 480px
.. figure:: /images/fig_13.png
    :align: right
    :width: 480px

    Test only.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_91.png
