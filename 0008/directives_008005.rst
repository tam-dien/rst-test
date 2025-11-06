.. file-id: 8005
.. generated: 2025-11-06T03:45:02.411122Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 7

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. code-block:: python

    print('hello')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 120px
.. figure:: /images/fig_59.png
    :align: right
    :width: 480px

    Performance case.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. code-block:: yaml

    key: value
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_94.png
    :align: right
    :width: 50%

    Caption with *emphasis*.

.. separator: 8

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 120px
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 7

.. figure:: /images/fig_68.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
