.. file-id: 30984
.. generated: 2025-11-06T03:45:06.647286Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 50%

.. separator: 9

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/fig_55.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 120px
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_13.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_51.png
    :align: left
    :width: 75%

    Demo figure.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_22.png
    :align: center
    :width: 75%

    Test only.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. code-block:: yaml

    key: value
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
