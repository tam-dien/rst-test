.. file-id: 19142
.. generated: 2025-11-06T03:45:04.470026Z

Directive Stress Suite
======================

.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_11.png
    :align: left
    :width: 240px

    Test only.

.. separator: 2

.. figure:: /images/fig_49.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: json

    { "k": "v" }

.. separator: 5

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_28.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_41.png
    :align: left
    :width: 120px

    Performance case.
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 50%
.. code-block:: yaml

    key: value
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 480px

.. separator: 3

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. figure:: /images/fig_34.png
    :align: center
    :width: 50%

    Demo figure.
.. figure:: /images/fig_65.png
    :align: center
    :width: 120px

    Sample caption.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

