.. file-id: 6393
.. generated: 2025-11-06T03:45:02.107309Z

Directive Stress Suite
======================

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 9

.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 120px
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_80.png
    :align: right
    :width: 480px

    Performance case.
.. figure:: /images/fig_77.png
    :align: center
    :width: 120px

    Test only.

.. separator: 3

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. code-block:: json

    { "k": "v" }
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 240px
.. figure:: /images/fig_28.png
    :align: right
    :width: 240px

    Caption with *emphasis*.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_75.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_20.png
    :align: center
    :width: 75%

    Performance case.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 75%
.. figure:: /images/fig_71.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
