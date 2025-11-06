.. file-id: 33917
.. generated: 2025-11-06T03:45:07.232885Z

Directive Stress Suite
======================

.. code-block:: yaml

    key: value

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 3

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 75%
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. figure:: /images/fig_39.png
    :align: left
    :width: 75%

    Demo figure.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 480px

.. separator: 3

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 240px

.. separator: 5

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_34.png
    :align: right
    :width: 75%

    Performance case.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 120px
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
