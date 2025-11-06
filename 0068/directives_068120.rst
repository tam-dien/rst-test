.. file-id: 68120
.. generated: 2025-11-06T03:45:14.176546Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_93.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python

    print('hello')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 10

.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_78.png
    :align: center
    :width: 120px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_94.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/fig_63.png
    :align: center
    :width: 75%

    Demo figure.
.. figure:: /images/fig_36.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 50%
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: /images/fig_78.png
    :align: left
    :width: 120px

    Performance case.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 50%
.. figure:: /images/fig_30.png
    :align: left
    :width: 75%

    Test only.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.

.. separator: 10

.. code-block:: text

    console.log("hello")

.. separator: 2

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_49.png
    :align: center
    :width: 240px

    Test only.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. code-block:: toml

    a = 1
