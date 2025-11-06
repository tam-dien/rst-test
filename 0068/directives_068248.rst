.. file-id: 68248
.. generated: 2025-11-06T03:45:14.210862Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_19.png
    :align: right
    :width: 480px

    Demo figure.

.. separator: 8

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_47.png
    :align: left
    :width: 75%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_60.png
    :align: right
    :width: 480px

    Test only.

.. separator: 7

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_39.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_95.png
    :align: center
    :width: 120px

    Demo figure.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 240px

.. separator: 8

.. code-block:: yaml

    key: value

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 75%
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

