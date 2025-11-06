.. file-id: 37564
.. generated: 2025-11-06T03:45:07.843559Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. code-block:: bash

    echo hello
.. admonition:: Important

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 480px
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 240px
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 480px
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_22.png
    :align: center
    :width: 50%

    Performance case.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 75%
.. figure:: /images/fig_75.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: json

    { "k": "v" }
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: yaml

    key: value
.. image:: /images/x.png
    :unknown-opt: foo
