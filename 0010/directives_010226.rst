.. file-id: 10226
.. generated: 2025-11-06T03:45:02.825861Z

Directive Stress Suite
======================

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 50%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: yaml

    key: value
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 75%
.. figure:: /images/fig_33.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 8

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 75%
.. figure:: /images/fig_50.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/fig_82.png
    :align: center
    :width: 480px

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 480px
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. code-block:: text

    console.log("hello")
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. invalid-directive::
    option1: value
